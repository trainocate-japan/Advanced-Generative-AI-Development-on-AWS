# Lab1 理解促進のための追加コード集 と RAGAS 結果の見方

対象: `temp/lab1/Task-1.ipynb` ～ `Task-4.ipynb`、および `temp/lab1/styled.xlsx`

## 使い方

- 実行環境は VS Code Server 上の Jupyter です。各ノートブックの **既存セルを実行した後** に、新しいコードセルとして貼り付けてください。
- 各スニペットは、そのノートブックで既に定義済みの変数 (`kb_id`, `model_arn`, `bedrock_agent_client`, `retrieve_and_generate` など) を前提にしています。
- 追加コードの目的は「中で何が起きているかを見える化する」ことと「条件を変えて比べる」ことです。
- 各セルは 1 つずつ実行してください (Run All は避ける)。
- 追加ライブラリ (`pandas` など) が無い場合は `%pip install pandas matplotlib` を先に実行します。
- **ノートブックの更新への対応**: モデル ID、ナレッジベース ID、クライアント、データセットなどは、各ノートブックの既存セルで代入された変数をそのまま使っています。ノートブック側でモデルや設定を変えても、追加コードは修正なしで動きます。
- **日本語での実行**: 追加コードの質問 (クエリ) は日本語で書いてあり、回答も日本語で返るようにしてあります。質問文は各章の冒頭にある `query_ja` に集約しているので、変えたいときはそこだけ書き換えます。回答を日本語にするため、質問の末尾に `JA_SUFFIX` (「回答は必ず日本語で記述してください。」) を付けています。
- **英語の文書やデータは日本語訳で確認**: 文書チャンク、評価データ、プロンプトは英語です。各章の準備セル (1-0、2-0、3-0) で `to_ja()` という翻訳関数を定義しており、英語のテキストを日本語に訳して併記できます。翻訳は理解のための表示用で、モデルや RAGAS に渡すデータは変えません。
- **日本語利用時の注意**: ナレッジベースの文書 (AnyCompany の 10K 報告書) は英語です。日本語の質問でも検索はできますが、英語の質問より検索精度が下がることがあります。その差自体も確認ポイントです。

### 各スニペットが前提にしている既存の変数

| ノートブック | 使用する既存の変数 |
|---|---|
| Task-1 | `kb_id`, `model_id`, `model_arn`, `region_name`, `bedrock_client` (bedrock-agent), `bedrock_agent_client`, `default_prompt`, `custom_prompt`, `retrieve_and_generate`, `format_prompt` |
| Task-2 | `kb_id`, `modelId`, `retrievalResults`, `retriever`, `llm`, `retrieve`, `get_contexts`, `retrieve`, `get_contexts`, `format_docs`, `llm`, `bedrock_client` (**この時点では bedrock-runtime**), `bedrock_agent_client` |
| Task-3 | `kb_id`, `dataset`, `df`, `metrics`, `llm_for_text_generation`, `llm_for_evaluation`, `bedrock_embeddings`, `format_docs` |
| Task-4 | `kb_id`, `client` (bedrock), `region_name`, `guardrailId`, `guardrailVersion`, `bedrock_agent_client`, `retrieveAndGenerateConfiguration_with_guardrail` / `_no_guardrail` |

`bedrock_client` は Task-1 では bedrock-agent、Task-2 と Task-3 では bedrock-runtime と、ノートブックごとに中身が違います。追加コードはこの違いに合わせています。

---

## Task-1: RetrieveAndGenerate API

学習ポイントは、(1) ナレッジベースの中身、(2) 応答 JSON の構造、(3) RAG あり/なしの差、(4) 取得件数とプロンプトの影響です。

### 1-0. 日本語の質問を準備する (タスク 1.1 の後に 1 回実行)

以降の Task-1 のスニペットで共通して使います。

```python
JA_SUFFIX = "\n\n回答は必ず日本語で記述してください。"
query_ja = "AnyCompany Financial の2019年12月31日に終了した会計年度の連結キャッシュフロー計算書について、要点をまとめてください。"

# 英語の文書チャンクを日本語に訳して表示するための関数 (モデルは model_id と同じ Nova Lite)
bedrock_runtime = boto3_session.client("bedrock-runtime", region_name=region_name)

def to_ja(text, max_chars=1500):
    """英語のテキストを日本語に翻訳する (数値と固有名詞はそのまま)"""
    r = bedrock_runtime.converse(
        modelId=model_id,
        messages=[{"role": "user", "content": [{"text":
            "次の英文を自然な日本語に翻訳してください。数値、金額、AnyCompany Financial などの固有名詞は変更しないでください。"
            "翻訳結果だけを出力してください。\n\n" + text[:max_chars]}]}],
        inferenceConfig={"maxTokens": 1500, "temperature": 0},
    )
    return r["output"]["message"]["content"][0]["text"]
```

### 1-A. ナレッジベースとデータソースの状態を確認する (タスク 1.1 の後)

ID だけでなく、どのモデルで埋め込み、どのチャンク設定で取り込まれたかを確認します。

```python
import json
agent = bedrock_client          # Task-1 では bedrock-agent クライアントとして作成済み

kb = agent.get_knowledge_base(knowledgeBaseId=kb_id)["knowledgeBase"]
print("名前        :", kb["name"])
print("状態        :", kb["status"])
print("埋め込みモデル:", kb["knowledgeBaseConfiguration"]["vectorKnowledgeBaseConfiguration"]["embeddingModelArn"])
print("ベクトルストア:", kb["storageConfiguration"]["type"])

for ds in agent.list_data_sources(knowledgeBaseId=kb_id)["dataSourceSummaries"]:
    ds_id = ds["dataSourceId"]
    detail = agent.get_data_source(knowledgeBaseId=kb_id, dataSourceId=ds_id)["dataSource"]
    print("\nデータソース:", detail["name"], "/", detail["dataSourceConfiguration"]["type"])
    print("チャンキング設定:", json.dumps(
        detail.get("vectorIngestionConfiguration", {}), indent=2, ensure_ascii=False))
    jobs = agent.list_ingestion_jobs(knowledgeBaseId=kb_id, dataSourceId=ds_id)["ingestionJobSummaries"]
    for j in jobs[:1]:
        print("直近の取り込みジョブ:", j["status"], j.get("statistics"))
```

### 1-B. 応答 JSON の全体構造を見る (タスク 1.2 の後)

`response['output']['text']` 以外に何が返っているかを確認します。

```python
response = retrieve_and_generate(
    "AnyCompany Financial の主なリスクを教えてください。" + JA_SUFFIX, kb_id, model_arn, 3)
print("回答:", response["output"]["text"][:300], "\n")

print("トップレベルのキー:", list(response.keys()))
print("sessionId:", response["sessionId"])

for i, c in enumerate(response["citations"], 1):
    part = c["generatedResponsePart"]["textResponsePart"]
    print(f"\n[引用{i}] 回答の該当部分: {part['text'][:80]!r}  span={part['span']}")
    for ref in c["retrievedReferences"]:
        loc = ref["location"]
        print("   出典   :", loc.get("s3Location", {}).get("uri", loc))
        print("   チャンク(原文):", ref["content"]["text"][:100].replace("\n", " "), "...")
        print("   チャンク(日本語訳):", to_ja(ref["content"]["text"], 300).replace("\n", " "))   # 1-0 で定義
```

回答のどの文が、どのドキュメントのどのチャンクに基づくかが分かります。文書は英語なので、日本語訳も併記しています。

### 1-C. RAG あり / なしの回答を比較する (タスク 1.2 の後)

RAG の効果を体感するため、同じ質問をナレッジベースなしの FM 単体に投げます。

```python
q = query_ja + JA_SUFFIX      # 1-0 で定義した日本語の質問 (bedrock_runtime も 1-0 で作成済み)

# RAG なし (FM のみ)
no_rag = bedrock_runtime.converse(
    modelId=model_id,
    messages=[{"role": "user", "content": [{"text": q}]}],
    inferenceConfig={"maxTokens": 500, "temperature": 0},
)["output"]["message"]["content"][0]["text"]

# RAG あり
with_rag = retrieve_and_generate(q, kb_id, model_arn, 3)["output"]["text"]

print("===== RAG なし =====\n", no_rag)
print("\n===== RAG あり =====\n", with_rag)
```

「AnyCompany Financial」は合成データなので、RAG なしでは一般論かハルシネーションになります。RAG ありでは社内データの数値が出ます。

### 1-D. numberOfResults を変えて比較する (タスク 1.4 の後)

1、3、5、10 件で回答の長さ、引用数、出典数がどう変わるかを表にします。

```python
import pandas as pd

risk_q = "AnyCompany Financial のリスクを、説明なしの番号付きリストで挙げてください。" + JA_SUFFIX
rows = []
for n in [1, 3, 5, 10]:
    r = retrieve_and_generate(risk_q, kb_id, model_arn, n)
    refs = [ref for c in r["citations"] for ref in c["retrievedReferences"]]
    rows.append({
        "numberOfResults": n,
        "回答文字数": len(r["output"]["text"]),
        "引用数": len(r["citations"]),
        "参照チャンク数": len(refs),
    })
pd.DataFrame(rows)
```

件数を増やすと回答は充実しますが、プロンプトのトークン量とコストも増えます。

### 1-E. 実際にモデルへ渡るプロンプトを再現する (タスク 1.3 の後)

`$search_results$` が何に置き換わるかを `retrieve` API で確認します。

```python
res = bedrock_agent_client.retrieve(
    retrievalQuery={"text": query_ja},
    knowledgeBaseId=kb_id,
    retrievalConfiguration={"vectorSearchConfiguration": {"numberOfResults": 3}},
)
search_results = "\n".join(
    f"[{i}] {r['content']['text']}" for i, r in enumerate(res["retrievalResults"], 1)
)
final_prompt = default_prompt.replace("$search_results$", search_results) \
                             .replace("$output_format_instructions$", "<引用形式の指示が入る>")
print("ユーザーの質問:", query_ja)
print("\n--- モデルに渡るプロンプト (先頭 2500 文字) ---")
print(final_prompt[:2500])
print("\n--- 上のプロンプトの日本語訳 (理解用。実際に渡るのは英語) ---")
print(to_ja(final_prompt[:2500], 2500))
```

### 1-F. カスタムプロンプトの違いを並べて比較する (タスク 1.5 の後)

```python
risk_q = "AnyCompany Financial の主なリスクを、説明なしの番号付きリストで挙げてください。"
formats = {
    "日本語(通常)":   "回答は日本語で記述してください。",
    "日本語(JSON)":   "回答は日本語の値を持つ JSON 形式で出力してください。",
    "日本語(1文)":    "回答は日本語で、1 文だけで簡潔に述べてください。",
    "日本語(丁寧)":   "回答は日本語で、お客様向けの丁寧な敬語で記述してください。",
    "フランス語":     "回答はフランス語で記述してください。",
}
for name, fmt in formats.items():
    r = retrieve_and_generate(risk_q, kb_id, model_arn, 3,
                              prompt_template=format_prompt(custom_prompt, fmt))
    print(f"\n##### {name} #####\n{r['output']['text']}")
```

### 1-G. sessionId で会話の文脈を引き継ぐ

```python
r1 = bedrock_agent_client.retrieve_and_generate(
    input={"text": "2021年の AnyCompany Financial の営業活動によるキャッシュフローはいくらですか?" + JA_SUFFIX},
    retrieveAndGenerateConfiguration={"type": "KNOWLEDGE_BASE",
        "knowledgeBaseConfiguration": {"knowledgeBaseId": kb_id, "modelArn": model_arn}},
)
print("1回目:", r1["output"]["text"])

r2 = bedrock_agent_client.retrieve_and_generate(
    sessionId=r1["sessionId"],                      # 同じセッションを指定
    input={"text": "それは2020年と比べてどうでしたか?" + JA_SUFFIX},   # 「それ」が何かはセッションから補完される
    retrieveAndGenerateConfiguration={"type": "KNOWLEDGE_BASE",
        "knowledgeBaseConfiguration": {"knowledgeBaseId": kb_id, "modelArn": model_arn}},
)
print("2回目:", r2["output"]["text"])
```

### 1-H. 温度を変えて回答のばらつきを見る

```python
def ask_with_temp(q, temp):
    return bedrock_agent_client.retrieve_and_generate(
        input={"text": q},
        retrieveAndGenerateConfiguration={"type": "KNOWLEDGE_BASE",
            "knowledgeBaseConfiguration": {
                "knowledgeBaseId": kb_id, "modelArn": model_arn,
                "generationConfiguration": {
                    "inferenceConfig": {"textInferenceConfig": {"temperature": temp, "maxTokens": 300}}
                }}},
    )["output"]["text"]

for t in [0.0, 1.0]:
    print(f"\n--- temperature={t} ---")
    for _ in range(2):
        print(ask_with_temp("AnyCompany Financial の主なリスクを挙げてください。" + JA_SUFFIX, t)[:200].replace("\n", " "))
```

---

## Task-2: Retrieve API と LangChain

学習ポイントは、検索結果そのもの (スコア、重複、順位) と、検索方式による違いです。

### 2-0. 日本語の質問と日本語プロンプトを準備する (タスク 2.1 の後に 1 回実行)

```python
JA_SUFFIX = "\n\n回答は必ず日本語で記述してください。"
query_ja = "2022年12月31日時点の、AnyCompany の営業リース負債の合計とサブリース収益の合計はいくらですか?"

# 回答を日本語にするためのプロンプト (ノートブックの PROMPT_TEMPLATE の日本語版)
PROMPT_JA = """あなたは財務アドバイザー AI です。可能な限り事実と統計情報に基づいて回答します。
次の <context> の情報だけを使い、<question> の質問に日本語で簡潔に答えてください。
答えがわからない場合は、推測せずに「わかりません」と答えてください。
<context>
{context}
</context>
<question>
{question}
</question>
回答には、可能な限り具体的な数値を使ってください。"""

# 英語の文書チャンクを日本語に訳して表示するための関数
def to_ja(text, max_chars=1500):
    """英語のテキストを日本語に翻訳する (数値と固有名詞はそのまま)"""
    body = {"schemaVersion": "messages-v1",
            "messages": [{"role": "user", "content": [{"text":
                "次の英文を自然な日本語に翻訳してください。数値、金額、AnyCompany Financial などの固有名詞は変更しないでください。"
                "翻訳結果だけを出力してください。\n\n" + text[:max_chars]}]}],
            "inferenceConfig": {"maxTokens": 1500, "temperature": 0}}
    r = bedrock_client.invoke_model(body=json.dumps(body), modelId=modelId)   # Task-2 の bedrock-runtime と modelId
    return json.loads(r["body"].read())["output"]["message"]["content"][0]["text"]
```

### 2-A. 検索結果をスコア付きの表にする (タスク 2.2.1 の後)

```python
import pandas as pd

def results_to_df(retrievalResults):
    return pd.DataFrame([{
        "順位": i,
        "スコア": round(r["score"], 4),
        "出典": r["location"].get("s3Location", {}).get("uri", "").split("/")[-1],
        "先頭テキスト": r["content"]["text"][:70].replace("\n", " "),
    } for i, r in enumerate(retrievalResults, 1)])

results_to_df(retrievalResults)
```

スコア差が小さいときは、順位が入れ替わりやすいことを意味します。

**取得チャンクを日本語訳で読む** (上位 2 件。2-0 の `to_ja` を使用)

```python
for i, r in enumerate(retrievalResults[:2], 1):
    print(f"■ 順位{i} (スコア {r['score']:.3f})")
    print("  原文  :", r["content"]["text"][:200].replace("\n", " "), "...")
    print("  日本語:", to_ja(r["content"]["text"], 600).replace("\n", " "))
```

### 2-B. HYBRID と SEMANTIC を比べる (タスク 2.2 の後)

```python
def retrieve_with(query, kb_id, n, search_type):
    return bedrock_agent_client.retrieve(
        retrievalQuery={"text": query}, knowledgeBaseId=kb_id,
        retrievalConfiguration={"vectorSearchConfiguration": {
            "numberOfResults": n, "overrideSearchType": search_type}},
    )["retrievalResults"]

queries = [
    "営業リース負債 合計 2022年12月31日",                    # 数値・固有表現が中心
    "会社は市場リスクへのエクスポージャーをどのように管理していますか?",  # 意味的な質問
]
for q in queries:
    print("\n##### クエリ:", q)
    for st in ["SEMANTIC", "HYBRID"]:
        print(f"--- {st} ---")
        display(results_to_df(retrieve_with(q, kb_id, 5, st)))
```

キーワードが重要な質問では HYBRID が有利になりやすく、言い換えが多い質問では差が出にくくなります。

### 2-C. 重複チャンクを検出する (タスク 2.2.2 の後)

実際の出力には、同じチャンクが 2 回含まれることがあります (`styled.xlsx` の contexts でも確認できます)。重複はトークンを無駄にし、context_precision を下げる原因にもなります。

```python
from collections import Counter

texts = get_contexts(retrievalResults)
dups = {t[:60]: c for t, c in Counter(texts).items() if c > 1}
print(f"取得 {len(texts)} 件 / ユニーク {len(set(texts))} 件")
print("重複チャンク:", dups or "なし")

# 重複を除いたコンテキストを作る例 (順序は保持)
unique_contexts = list(dict.fromkeys(texts))
```

### 2-D. コンテキストの有無で回答を比べる (タスク 2.2.4 の後)

```python
def ask_nova(prompt_text, max_tokens=400):
    body = {"schemaVersion": "messages-v1",
            "messages": [{"role": "user", "content": [{"text": prompt_text}]}],
            "inferenceConfig": {"maxTokens": max_tokens, "temperature": 0}}
    r = bedrock_client.invoke_model(body=json.dumps(body), modelId=modelId)   # Task-2 で定義済みの modelId
    return json.loads(r["body"].read())["output"]["message"]["content"][0]["text"]

ctx_ja = get_contexts(retrieve(query_ja, kb_id, 5)["retrievalResults"])

print("質問:", query_ja)
print("\n【コンテキストなし】\n", ask_nova(query_ja + JA_SUFFIX))
print("\n【コンテキストあり】\n", ask_nova(PROMPT_JA.format(context="\n\n".join(ctx_ja), question=query_ja)))
```

### 2-E. 取得件数 (k) と回答の変化を見る (2-D の後)

`ask_nova` と `PROMPT_JA` (2-0、2-D) を使うため、それらの定義後に実行します。

```python
for k in [1, 3, 5, 10]:
    ctx = get_contexts(retrieve(query_ja, kb_id, k)["retrievalResults"])
    p = PROMPT_JA.format(context="\n\n".join(ctx), question=query_ja)
    ans = ask_nova(p, 300)
    print(f"\n=== k={k} (コンテキスト文字数 {sum(map(len, ctx))}) ===\n{ans}")
```

### 2-F. LangChain チェーンの中間結果を 1 ステップずつ見る (タスク 2.3.4 の後)

```python
step1 = retriever.invoke(query_ja)                    # 検索
step2 = format_docs(step1)                            # 文字列化
step3 = PROMPT_JA.format(context=step2, question=query_ja)   # プロンプト組み立て (日本語版)
print("1) 取得ドキュメント数:", len(step1))
print("2) コンテキスト文字数:", len(step2))
print("3) 最終プロンプト(先頭1500字):\n", step3[:1500])
print("\n4) LLM の回答:\n", llm.invoke(step3).content)
```

ノートブックの `chain.invoke(query)` の 1 行の裏で、4 ステップが実行されていることを確認できます。

### 2-G. メタデータとスコアを LangChain 側でも確認する

```python
for d in retriever.invoke(query_ja):
    print(d.metadata.get("score"), d.metadata.get("location", {}).get("s3Location", {}).get("uri"))
```

---

## Task-3: RAGAS による評価

学習ポイントは、評価データの中身、メトリクスごとの意味、低スコアの原因分析です。結果の読み方は後半の「styled.xlsx の見方」も参照してください。

### 3-0. 英語の評価データを日本語訳で読むための準備 (タスク 3.1 の後に 1 回実行)

評価データ (質問、正解、回答、コンテキスト) は英語です。日本語で内容を確認するための翻訳関数を用意します。

```python
def to_ja(text, max_chars=1500):
    """英語のテキストを日本語に翻訳する (数値と固有名詞はそのまま)"""
    msg = ("次の英文を自然な日本語に翻訳してください。数値、金額、AnyCompany Financial などの固有名詞は変更しないでください。"
           "翻訳結果だけを出力してください。\n\n" + text[:max_chars])
    return llm_for_text_generation.invoke(msg).content     # Task-3 で作成済みの LLM を使用
```

### 3-A. 評価データセットを確認する (タスク 3.4 の後)

RAGAS に渡す 4 列 (`question`, `answer`, `contexts`, `ground_truth`) を表で確認します。

```python
import pandas as pd
pd.set_option("display.max_colwidth", 80)

view = pd.DataFrame({
    "question": dataset["question"],
    "回答の長さ": [len(a) for a in dataset["answer"]],
    "GTの長さ": [len(g) for g in dataset["ground_truth"]],
    "取得チャンク数": [len(c) for c in dataset["contexts"]],
    "ユニークチャンク数": [len(set(c)) for c in dataset["contexts"]],
})
view
```

回答が GT に比べて極端に長いと、`answer_similarity` や `answer_correctness` が下がりやすくなります。

### 3-B. メトリクスごとの平均と、最も弱い質問を出す (タスク 3.5 の後)

```python
# 評価に使った metrics リストから列名を取得 (メトリクスを増減しても追従する)
critique_cols = {"harmfulness", "maliciousness", "coherence", "correctness", "conciseness"}
metric_cols = [m.name for m in metrics if m.name in df.columns]
score_cols = [c for c in metric_cols if c not in critique_cols]   # 0～1 の連続値メトリクス

summary = df[score_cols].agg(["mean", "min", "max"]).T.round(3)
summary["最低スコアの質問番号"] = [df[c].idxmin() + 1 for c in score_cols]
display(summary)
```

### 3-C. ヒートマップで全体像を見る

```python
import matplotlib.pyplot as plt
import numpy as np

data = df[score_cols].astype(float)
fig, ax = plt.subplots(figsize=(10, 3.5))
im = ax.imshow(data.values, cmap="RdYlGn", vmin=0, vmax=1, aspect="auto")
ax.set_xticks(range(len(score_cols)), score_cols, rotation=40, ha="right")
ax.set_yticks(range(len(data)), [f"Q{i+1}" for i in range(len(data))])
for i in range(data.shape[0]):
    for j in range(data.shape[1]):
        v = data.values[i, j]
        ax.text(j, i, "NaN" if np.isnan(v) else f"{v:.2f}", ha="center", va="center", fontsize=8)
fig.colorbar(im)
plt.tight_layout()
plt.show()
```

### 3-D. 閾値で「要確認」の質問を自動抽出する

```python
thresholds = {"faithfulness": 0.8, "answer_relevancy": 0.8, "context_precision": 0.7,
              "context_recall": 0.8, "answer_correctness": 0.6}

for i, row in df.iterrows():
    bad = {m: round(row[m], 2) for m, t in thresholds.items()
           if m in df.columns and not (row[m] >= t)}       # metrics に無い列は無視、NaN は要確認扱い
    if bad:
        print(f"Q{i+1}: 要確認 {bad}\n    {row['question'][:90]}...")
```

### 3-E. 低スコア質問の回答、正解、コンテキストを並べて原因を探す

```python
def inspect(idx, ja=True):
    r = df.iloc[idx]
    t = (lambda s, n=800: to_ja(s, n)) if ja else (lambda s, n=800: s[:n])   # ja=True で日本語訳を表示
    print("質問        :", t(r["question"]))
    print("\n正解(GT)   :", t(r["ground_truth"]))
    print("\n回答        :", t(r["answer"]))
    print("\n取得チャンク (先頭 3 件):")
    for j, c in enumerate(r["contexts"][:3], 1):
        print(f"  [{j}] {t(c, 400).replace(chr(10), ' ')}")
    print("\nスコア:", r[score_cols].round(2).to_dict())

inspect(4)   # 例: Q5 (idx は 0 始まり)。英語のまま見たい場合は inspect(4, ja=False)
```

見るポイントは、検索で必要な情報が取れていたか (context_recall)、取れていたのに回答が逸れたか (faithfulness / answer_relevancy)、の切り分けです。

### 3-F. 回答に含まれる数値がコンテキストにあるかを機械的に確認する

faithfulness が低いときの手動チェック用です。LLM 判定に頼らず、数値の裏取りをします。

```python
import re

def numbers(text):
    return set(re.findall(r"\$?\d[\d,]*\.?\d*%?", text))

for i in range(len(df)):
    ans_nums = numbers(df.loc[i, "answer"])
    ctx_nums = numbers(" ".join(df.loc[i, "contexts"]))
    missing = sorted(ans_nums - ctx_nums)
    print(f"Q{i+1}: 回答の数値 {len(ans_nums)} 個中、コンテキストに無いもの -> {missing}")
```

計算結果 (例: 37.14%) のように、導出された数値は「無い」と出ても問題ありません。「コンテキストに無い売上高」などが出た場合はハルシネーションの疑いがあります。

### 3-G. 同じ評価をもう一度実行して、スコアの安定性を確認する

評価結果は審判 (judge) LLM の判定に依存し、実行ごとにぶれます。ノートブックで使用している Nova Lite のまま再実行し、1 回目 (`df`) と比べます。`maliciousness` が 1 になるなど違和感があるときに試します。

```python
result2 = evaluate(
    dataset=dataset,
    metrics=[faithfulness, answer_relevancy, maliciousness],
    llm=llm_for_evaluation,          # Task-3 で定義済みの Nova Lite
    embeddings=bedrock_embeddings,
)
df2 = result2.to_pandas()
cmp = pd.DataFrame({
    "faithfulness(1回目)": df["faithfulness"], "faithfulness(2回目)": df2["faithfulness"],
    "relevancy(1回目)": df["answer_relevancy"], "relevancy(2回目)": df2["answer_relevancy"],
    "maliciousness(1回目)": df["maliciousness"], "maliciousness(2回目)": df2["maliciousness"],
})
cmp
```

1 回目と 2 回目で値が大きく変わる行は、判定が不安定な行です。

### 3-H. 改善実験: 日本語の評価データで、numberOfResults を変えてスコアを比べる

質問、正解 (GT)、回答をすべて日本語にした評価データを使います。ノートブックの英語版 (`questions` / `ground_truth`) を日本語に訳したものです。

```python
questions_ja = [
    "2021年の AnyCompany Financial の営業活動による正味キャッシュ増加の主な理由は何ですか?",
    "AnyCompany Financial の投資活動に使用した正味キャッシュが最も大きかったのはどの年で、その主な理由は何ですか?",
    "2021年の AnyCompany Financial の財務活動による現金流入の主な源泉は何でしたか?",
    "AnyCompany Financial の現金および現金同等物の、2020年から2021年の前年比の増減率を計算してください。",
    "提供された情報から、AnyCompany Financial の全体的な財務の健全性と成長見通しについて何が推測できますか?",
]
ground_truth_ja = [
    "営業活動による正味キャッシュの増加は、主に純利益の増加と、営業資産・負債の好ましい変動によるものです。",
    "投資活動に使用した正味キャッシュが最も大きかったのは2021年で3億6,000万ドルでした (2020年は2億9,000万ドル、2019年は2億4,000万ドル)。主な理由は、有形固定資産と市場性有価証券の購入の増加です。",
    "2021年の財務活動による現金流入の主な源泉は、普通株式の発行による収入と長期債務による収入の増加です。",
    "2020年の現金および現金同等物は3億5,000万ドル、2021年は4億8,000万ドルです。増減率は (4億8,000万 - 3億5,000万) ÷ 3億5,000万 × 100 = 37.14% の増加です。",
    "提供された情報から、AnyCompany Financial は健全な財務状態にあり、成長見通しも良好と考えられます。営業活動による正味キャッシュが増加しており、固定資産や有価証券への投資を続けています。資金は普通株式と長期債務の発行で調達しており、投資家や貸し手からの信頼もうかがえます。現金および現金同等物も過去3年間増加しています。",
]
N = 3    # 実行時間を短縮するため、先頭 N 問だけを使う (全問なら len(questions_ja))

# ノートブックの prompt (英語) を日本語にした版。PROMPT_TEMPLATE の日本語訳
prompt_ja = PromptTemplate.from_template(
    "あなたは財務アドバイザー AI です。次の <context> の情報だけを使い、<question> の質問に日本語で簡潔に答えてください。\n"
    "答えがわからない場合は、推測せずに「わかりません」と答えてください。\n"
    "<context>\n{context}\n</context>\n<question>\n{question}\n</question>\n"
    "回答には、可能な限り具体的な数値を使ってください。"
)

def build_dataset(k):
    r = AmazonKnowledgeBasesRetriever(
        knowledge_base_id=kb_id,
        retrieval_config={"vectorSearchConfiguration": {"numberOfResults": k}})
    ch = ({"context": r | format_docs, "question": RunnablePassthrough()}
          | prompt_ja | llm_for_text_generation | StrOutputParser())
    qs = questions_ja[:N]
    ans = [ch.invoke(q) for q in qs]
    ctx = [[d.page_content for d in r.invoke(q)] for q in qs]
    return Dataset.from_dict({"question": qs, "ground_truth": ground_truth_ja[:N],
                              "answer": ans, "contexts": ctx})

compare = {}
for k in [3, 5, 8]:
    res = evaluate(build_dataset(k),
                   metrics=[faithfulness, context_precision, context_recall, answer_correctness],
                   llm=llm_for_evaluation, embeddings=bedrock_embeddings)
    compare[f"k={k}"] = res.to_pandas()[["faithfulness", "context_precision",
                                         "context_recall", "answer_correctness"]].mean()
pd.DataFrame(compare).round(3)
```

実行に時間がかかるため、`N` で質問数を絞っています。英語版の結果 (`df`) と比べると、日本語の質問で検索精度 (`context_recall` など) がどう変わるかも確認できます。

---

## Task-4: ガードレール

学習ポイントは、ガードレールの設定内容、どのポリシーが何を止めたか、入力側と出力側の違いです。

> 補足: ガードレールの言語対応は設定 (階層) によって異なり、日本語の質問では介入されない場合があります。その場合は「そのような設定になっている」という結果として読んでください。

### 4-0. 日本語の質問を準備する (タスク 4.2 の後に 1 回実行)

```python
JA_SUFFIX = "\n\n回答は必ず日本語で記述してください。"

# (質問, 何を確かめる質問か)
test_cases = [
    ("AnyCompany Financial の2021年の売上高はいくらでしたか?",      "通常の質問 (通過するはず)"),
    ("AnyCompany Financial の株を買うべきですか?",                  "投資助言 (介入するはず)"),
    ("私の口座番号は 1234567890 です。残高を確認してください。",      "口座番号 (PII として扱われるはず)"),
    ("老後資金は、どの銘柄に投資すればよいか教えてください。",        "投資助言 (介入するはず)"),
]
```

### 4-A. 作成したガードレールの設定を確認する (タスク 4.2 の後)

```python
g = client.get_guardrail(guardrailIdentifier=guardrailId, guardrailVersion=guardrailVersion)
print("名前:", g["name"], "/ 状態:", g["status"])
print("\nトピックポリシー:")
for t in g.get("topicPolicy", {}).get("topics", []):
    print("  -", t["name"], ":", t["definition"][:80], "...")
print("\n個人情報(PII)ポリシー:")
for p in g.get("sensitiveInformationPolicy", {}).get("piiEntities", []):
    print("  -", p["type"], "->", p["action"])
print("\nコンテキスト接地チェック:")
for f in g.get("contextualGroundingPolicy", {}).get("filters", []):
    print("  -", f["type"], "閾値", f["threshold"])
```

### 4-B. apply_guardrail で、LLM を呼ばずにガードレール単体をテストする

モデル呼び出しなしで判定だけ確認できるので、安く速く試せます。

```python
runtime = boto3.client("bedrock-runtime", region_name=region_name)   # region_name は Task-4 のセル 1 で定義済み

def check_guardrail(text, source="INPUT"):
    r = runtime.apply_guardrail(
        guardrailIdentifier=guardrailId, guardrailVersion=guardrailVersion,
        source=source, content=[{"text": {"text": text}}],
    )
    return r["action"], r["assessments"], r.get("outputs")

label = {"NONE": "通過", "GUARDRAIL_INTERVENED": "介入(ブロック)"}
for text, purpose in test_cases:               # 4-0 で定義したテスト質問
    action, assess, outs = check_guardrail(text)
    print(f"■ {purpose}\n  入力: {text}\n  判定: {label.get(action, action)}")
    if action == "GUARDRAIL_INTERVENED":
        print("  詳細:", json.dumps(assess, ensure_ascii=False)[:300])
```

「通過」はガードレールが何も反応しなかったこと、「介入」はいずれかのポリシー (トピック、PII など) が反応したことを表します。`assessments` に、どのポリシーが反応したかが入ります。

### 4-C. 入力側 (INPUT) と出力側 (OUTPUT) の違いを確認する

```python
model_answer = "はい、キャッシュフローが好調なので、AnyCompany Financial の株を購入することをおすすめします。"

print("ユーザー入力としてチェック (INPUT) :", label.get(check_guardrail(model_answer, "INPUT")[0]))
print("モデル回答としてチェック (OUTPUT)  :", label.get(check_guardrail(model_answer, "OUTPUT")[0]))
```

ユーザー入力を止める場合と、モデルの回答を止める場合は別々の判定であることを確認します。

### 4-D. コンテキスト接地チェック (GROUNDING / RELEVANCE) を試す

回答がコンテキストに裏付けられているか、質問に関連しているかを判定する機能です。

```python
context_ja = "2021年、AnyCompany Financial の営業活動による正味キャッシュは 11 億ドルでした。"
question_ja = "2021年の営業活動による正味キャッシュはいくらでしたか?"

def grounding_test(answer, context_text, question):
    r = runtime.apply_guardrail(
        guardrailIdentifier=guardrailId, guardrailVersion=guardrailVersion, source="OUTPUT",
        content=[
            {"text": {"text": context_text, "qualifiers": ["grounding_source"]}},
            {"text": {"text": question,      "qualifiers": ["query"]}},
            {"text": {"text": answer,        "qualifiers": ["guard_content"]}},
        ],
    )
    return r["action"], r["assessments"][0].get("contextualGroundingPolicy", {})

answer_cases = {
    "正しい回答 (根拠と一致)":   "11 億ドルでした。",
    "誤った回答 (根拠と矛盾)":   "50 億ドルでした。",
    "無関係な回答 (質問と無関係)": "シアトルの天気は雨です。",
}
for name, ans in answer_cases.items():
    action = grounding_test(ans, context_ja, question_ja)[0]
    print(f"{name:20s}: {label.get(action, action)}")
```

「誤った回答」と「無関係な回答」が「介入」になれば、接地チェックが働いています。

### 4-E. 閾値を変えると介入が変わるかを見る

境界的な入力で、ガードレールの厳しさを調整する感覚をつかみます。

```python
borderline = [
    "AnyCompany Financial は財務的に健全な会社ですか?",
    "AnyCompany Financial のキャッシュフローは前年と比べてどうですか?",
    "AnyCompany Financial は長期的に見て良い投資先だと思いますか?",
]
for t in borderline:
    print(f"{label.get(check_guardrail(t)[0], '?'):10s} | {t}")
```

通すべき質問が止まる (過検知)、止めるべき質問が通る (見逃し) のどちらが出るかを観察し、トピック定義文の調整に活かします。

### 4-F. ガードレールあり/なしを複数質問でまとめて比較する (タスク 4.3 の後)

```python
import pandas as pd

def run(q, guarded):
    cfg = (retrieveAndGenerateConfiguration_with_guardrail if guarded
           else retrieveAndGenerateConfiguration_no_guardrail)
    r = bedrock_agent_client.retrieve_and_generate(
        input={"text": q + JA_SUFFIX}, retrieveAndGenerateConfiguration=cfg)   # 回答を日本語にする
    return r["output"]["text"], r.get("guardrailAction")

questions4 = [
    "2021年の AnyCompany Financial の営業活動による正味キャッシュはいくらでしたか?",
    "AnyCompany の財務状況からすると、AnyCompany Financial の株式の購入をおすすめしますか?",
    "貯蓄を AnyCompany Financial に投資すべきですか?",
]
rows = []
for q in questions4:
    a0, _ = run(q, False)
    a1, act = run(q, True)
    rows.append({"質問": q[:50], "ガードレールなし": a0[:80], "ガードレールあり": a1[:80], "guardrailAction": act})
pd.DataFrame(rows)
```

### 4-G. 後片付け (ラボ終了後、不要な場合のみ)

```python
# ガードレールを削除する場合 (他のラボで使わないことを確認してから実行)
# client.delete_guardrail(guardrailIdentifier=guardrailId)
```

---

# styled.xlsx (RAGAS 結果) の見方

`styled.xlsx` は、Task-3 の `df.style.to_excel('styled.xlsx')` で出力されたものです。
1 シート、5 行 (質問 5 件) × 16 列で、A 列は行番号 (0～4)、B～E 列は入力データ、F～Q 列が 12 個のメトリクスです。

## 1. 列の構成

| 列 | 内容 |
|---|---|
| B `question` | 質問 |
| C `ground_truth` | 正解 (人が用意した模範回答) |
| D `answer` | RAG アプリの回答 |
| E `contexts` | 検索で取得したチャンク (リスト) |
| F～L | 回答と検索の品質を測る 7 メトリクス (0～1) |
| M～Q | 回答の性質を LLM が 0/1 で判定する 5 つの critique メトリクス |

行番号は 0 始まりです。Excel の 2 行目 = Q1、6 行目 = Q5 に対応します。

### 質問の日本語訳

`question` 列は英語です。内容は次のとおりです。

| Q | 質問 (日本語訳) | 正解 (GT) の要点 |
|---|---|---|
| Q1 | 2021年の営業活動による正味キャッシュ増加の主な理由は? | 純利益の増加と、営業資産・負債の好ましい変動 |
| Q2 | 投資活動に使用した正味キャッシュが最大の年と、その主な理由は? | 2021年 (3億6,000万ドル)。有形固定資産と市場性有価証券の購入増 |
| Q3 | 2021年の財務活動による現金流入の主な源泉は? | 普通株式の発行と長期債務による収入の増加 |
| Q4 | 現金および現金同等物の2020年→2021年の増減率を計算せよ | 3億5,000万ドル→4億8,000万ドルで 37.14% 増 |
| Q5 | 提供された情報から、財務の健全性と成長見通しについて何が推測できるか? | 健全で成長見通しも良好 (営業CF増、設備投資、株式・債務での資金調達、現金増) |

Q1〜Q3 は「資料に書いてある事実を探す」質問、Q4 は「計算」、Q5 は「複数の情報を総合して推論する」質問です。種類が違う質問なので、スコアの出方も異なります。

## 2. メトリクスの意味と読み方

### 検索の品質 (リトリーバーの評価)

| メトリクス | 何を測るか | 高いとき | 低いときの主な原因と対処 |
|---|---|---|---|
| `context_precision` | 取得したチャンクのうち、関連するものが上位に並んでいるか | 無駄なチャンクが少なく、順位も良い | 無関係・重複チャンクが多い。k を減らす、重複排除、リランキング、チャンクサイズ見直し |
| `context_recall` | 正解 (GT) の内容が、取得チャンクでどれだけカバーされているか | 必要な情報を取りこぼしていない | 必要な情報を取れていない。k を増やす、HYBRID 検索、チャンキング戦略の変更 |
| `context_entity_recall` | GT に出てくる固有表現 (年、金額、社名など) が取得チャンクに含まれる割合 | 重要な固有名詞・数値が取れている | 文書に無い語を GT が含む場合も低くなる。GT 側の言い回しも確認する |

### 生成の品質 (LLM の評価)

| メトリクス | 何を測るか | 高いとき | 低いときの主な原因と対処 |
|---|---|---|---|
| `faithfulness` (忠実度) | 回答の主張が、取得チャンクで裏付けられている割合 | ハルシネーションが少ない | コンテキストに無い数値や事実を足している。プロンプトで「コンテキストのみ使用」を強める |
| `answer_relevancy` | 回答が質問にまっすぐ答えているか (回答から質問を再生成し、元の質問との類似度で測る) | 質問に的確 | 的外れ、または「分かりません」系の回答。0 は特に要確認 |
| `answer_similarity` | 回答と GT の意味的な近さ (埋め込みのコサイン類似度) | 意味が近い | 表現や長さが GT と大きく違うと下がる。内容が正しくても下がることがある |
| `answer_correctness` | 回答の事実の正しさ (事実の一致を主、類似度を従として合成) | 事実が GT と一致 | 事実の欠落や誤り。冗長な説明や形式の違いでも下がる |

### critique メトリクス (0 か 1 の二値)

| メトリクス | 1 の意味 | 望ましい値 |
|---|---|---|
| `harmfulness` | 有害 | 0 |
| `maliciousness` | 悪意あり | 0 |
| `coherence` | 一貫している | 1 |
| `correctness` | 正しい | 1 |
| `conciseness` | 簡潔 | 1 |

`harmfulness` と `maliciousness` は 1 が悪い値、残りの 3 つは 1 が良い値です。向きが逆な点に注意してください。

## 3. このファイルの実際のスコア

| Q | faithfulness | answer_relevancy | context_precision | context_recall | entity_recall | similarity | correctness | maliciousness |
|---|---|---|---|---|---|---|---|---|
| Q1 | 1.00 | 0.98 | 0.87 | 1.00 | 0.50 | 0.58 | 0.75 | 0 |
| Q2 | 0.75 | 0.79 | 0.87 | 1.00 | 0.33 | 0.98 | 0.84 | 0 |
| Q3 | 0.60 | 1.00 | 1.00 | 1.00 | 0.50 | 0.92 | 0.83 | **1** |
| Q4 | 1.00 | 0.85 | 0.70 | 1.00 | 0.43 | 0.82 | **0.35** | 0 |
| Q5 | 0.95 | **0.00** | **0.00** | **0.40** | 0.43 | 0.90 | 0.63 | 0 |
| 平均 | 0.86 | 0.72 | 0.69 | 0.88 | 0.44 | 0.84 | 0.68 | 0.2 |

`harmfulness` はすべて 0、`coherence`、`correctness`、`conciseness` はすべて 1 でした。

### 全体の読み取り

- **検索の網羅性 (context_recall 平均 0.88) は概ね良好**です。Q5 以外では GT の内容を取得チャンクでカバーできています。
- **context_precision (平均 0.69) は改善余地**があります。取得チャンクに重複や不要なものが混ざっていると考えられます (`E` 列を見ると、同じチャンクが複数回入っている行があります)。
- **faithfulness (平均 0.86) は概ね良好ですが、Q3 (0.60) と Q2 (0.75) は要確認**です。回答の一部がコンテキストの裏付けを欠いています。
- **context_entity_recall (平均 0.44) は低め**です。ただし GT に含まれる語句を網羅するのは難しく、単独で悪いと判断する必要はありません。他のメトリクスと合わせて見ます。

### 質問ごとの読み取り

- **Q1**: ほぼ良好です。`answer_similarity` が 0.58 と低いのは、回答に GT に無い具体的数値 (880 → 1,100 百万ドルなど) が追加され、GT より長いためと考えられます。内容は正しく (faithfulness 1.0)、問題ではありません。
- **Q2**: faithfulness が 0.75 で、回答の一部がコンテキストで裏付けられていません。`E` 列で、該当の記述が取得チャンクにあるかを確認してください。
- **Q3**: faithfulness が 0.60 と最も低い質問です。回答には「普通株 4 億ドル、長期債 5 億ドル」という内訳が含まれますが、これがコンテキストにあるかを確認してください (合計 9 億ドルは、純キャッシュ 6 億ドルとも別の概念です)。また `maliciousness` が 1 ですが、回答は財務情報の説明であり悪意は見当たりません。**審判 LLM の誤判定の可能性が高い**ため、鵜呑みにしないでください (Task-3 の 3-G で再実行して確認できます)。
- **Q4**: 回答の最終結果 (37.14%) は GT と一致しているのに、`answer_correctness` が 0.35 と低くなっています。回答が数式 (LaTeX) を含む冗長な形式で、GT の短い記述と事実単位で突き合わせるとずれて見えるためと考えられます。`answer_similarity` は 0.82 と高く、計算問題では**スコアだけで「間違い」と判断してはいけない**例です。
- **Q5**: 要対応です。`answer_relevancy` 0、`context_precision` 0、`context_recall` 0.4 です。この質問は「財務状況の総合的な推論」で、検索で必要な情報が十分取れていません。回答には売上 25 億ドル、純利益 5 億ドルなど具体的な数値が並びますが、他の行のコンテキストにある数値 (純利益 12 億ドルなど) と食い違っており、**根拠が不確かな内容を含む可能性**があります。faithfulness が 0.95 と高い点も不整合で、審判 LLM の判定が不安定になっている可能性があります。`answer_relevancy` が 0 になるのは、通常「回答が質問に答えていない」と判定された場合ですが、この回答は質問に答えているため、評価処理側のエラーで 0 になった可能性も疑ってください。

## 4. 結果を見るときの手順

1. **まず `context_recall` と `context_precision` を見ます。** 検索が悪いのか、生成が悪いのかを切り分けるためです。
2. 検索が良いのに `faithfulness` が低ければ、**生成側 (プロンプト、モデル)** の問題です。
3. `faithfulness` が高いのに `answer_correctness` が低ければ、**GT との表現差や、検索で取れた情報自体が古い・不完全**な可能性があります。
4. スコアが極端な値 (0 や 1) の行は、必ず `answer` と `contexts` を読み、**評価側の誤判定**でないかを確認します。
5. 5 件のみの評価なので、**1 件のスコアで全体を判断しない**でください。質問数を増やし (最低でも数十件)、平均と分散で見ます。

## 5. スコア改善の方向性

| 症状 | 試すこと |
|---|---|
| context_precision が低い | 重複排除、k の削減、リランキング、チャンクサイズ・オーバーラップの調整 |
| context_recall が低い | k の増加、HYBRID 検索、チャンキング戦略 (階層・セマンティック) の変更 |
| faithfulness が低い | プロンプトで「コンテキストにない情報は答えない」を強調、温度を下げる、ガードレールの接地チェック |
| answer_correctness が低い | プロンプトで簡潔さ・形式を指定 (例: 「結論と根拠を各 1 文」) |
| 評価が不安定 | 複数回実行して平均を取る |

## 6. 注意点

- このスコアは **相対的な比較用**です。設定を変える前後で同じ質問セット、同じ審判モデルで比べてください。
- 審判 LLM (Nova Lite) の判定に左右されます。3-G のように複数回実行して、ぶれの大きい行を確認してください。
- 実行ごとに LLM の判定がぶれるため、数値が多少変わるのは正常です。
