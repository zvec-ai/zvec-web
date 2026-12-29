# 全文检索 (/zh/docs/db/data-operations/query/fts)





全文检索通过匹配文本内容来查找 Document，使用 [BM25](https://en.wikipedia.org/wiki/Okapi_BM25) 相关性评分进行排序。支持自然语言查询、精确短语匹配和布尔运算符。

***

## 前提条件 [#前提条件]

本指南假设你已经打开了一个 Collection，并准备好了一个 `collection` 对象。

<Accordions type="single">
  <Accordion title="示例 Collection 设置">
    此示例 Collection 包含一个启用了全文索引的 `content` 字段和一个标量字段 `category`。无需向量字段 — Zvec 支持纯全文检索的 Collection。

    <CodeBlockTabs defaultValue="Python" groupId="code-demo">
      <CodeBlockTabsList>
        <CodeBlockTabsTrigger value="Python">
          Python
        </CodeBlockTabsTrigger>

        <CodeBlockTabsTrigger value="Node.js">
          Node.js
        </CodeBlockTabsTrigger>

        <CodeBlockTabsTrigger value="Java">
          Java
        </CodeBlockTabsTrigger>
      </CodeBlockTabsList>

      <CodeBlockTab value="Python">
        ```python  title="创建一个全文检索 Collection" 
        import zvec

        # [!code word:FtsIndexParam]
        # [!code word:content]
        collection_schema = zvec.CollectionSchema(  # [!code highlight]
            name="article_collection",
            fields=[
                zvec.FieldSchema(
                    name="category",
                    data_type=zvec.DataType.STRING,
                    nullable=False,
                ),
                zvec.FieldSchema(
                    name="content",
                    data_type=zvec.DataType.STRING,
                    nullable=False,
                    index_param=zvec.FtsIndexParam(  # [!code highlight]
                        tokenizer_name="jieba",
                    ),
                ),
            ],
        )

        collection = zvec.create_and_open(
            path="/path/to/collection",
            schema=collection_schema,
        )
        ```

        ```python  title="插入示例 Document" 
        collection.insert([
            zvec.Doc(id="doc_0", fields={"category": "技术", "content": "向量数据库与嵌入表示入门"}),
            zvec.Doc(id="doc_1", fields={"category": "技术", "content": "自然语言处理中的机器学习模型"}),
            zvec.Doc(id="doc_2", fields={"category": "科学", "content": "深度学习与神经网络架构"}),
            zvec.Doc(id="doc_3", fields={"category": "技术", "content": "向量搜索与精确短语匹配"}),
            zvec.Doc(id="doc_4", fields={"category": "科学", "content": "机器学习基础入门"}),
        ])
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Node.js">
        ```ts  title="创建一个全文检索 Collection"
        import { ZVecCollectionSchema, ZVecCreateAndOpen, ZVecDataType, ZVecIndexType } from "@zvec/zvec";

        // [!code word:FTS]
        // [!code word:content]
        const collectionSchema = new ZVecCollectionSchema({  // [!code highlight]
            name: "article_collection",
            fields: [
                {
                    name: "category",
                    dataType: ZVecDataType.STRING,
                    nullable: false
                },
                {
                    name: "content",
                    dataType: ZVecDataType.STRING,
                    nullable: false,
                    indexParams: {
                        indexType: ZVecIndexType.FTS,  // [!code highlight]
                        tokenizerName: "jieba"
                    }
                }
            ]
        });

        const collection = ZVecCreateAndOpen("/path/to/collection", collectionSchema);
        ```

        ```ts  title="插入示例 Document"
        collection.insertSync([
            { id: "doc_0", fields: { category: "技术", content: "向量数据库与嵌入表示入门" } },
            { id: "doc_1", fields: { category: "技术", content: "自然语言处理中的机器学习模型" } },
            { id: "doc_2", fields: { category: "科学", content: "深度学习与神经网络架构" } },
            { id: "doc_3", fields: { category: "技术", content: "向量搜索与精确短语匹配" } },
            { id: "doc_4", fields: { category: "科学", content: "机器学习基础入门" } }
        ]);
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Java">
        ```java  title="创建一个全文检索 Collection"
        // [!code word:createFTS]
        // [!code word:content]
        import org.zvec.binding.*;

        CollectionSchema collectionSchema = new CollectionSchema("article_collection");   // [!code highlight]

        try (FieldSchema category = new FieldSchema("category", DataType.STRING, false, 0)) {
            collectionSchema.addField(category);
        }

        try (FieldSchema content = new FieldSchema("content", DataType.STRING, false, 0);
             IndexParams fts = IndexParams.createFTS("jieba", null, null)) {   // [!code highlight]
            content.setIndexParams(fts);
            collectionSchema.addField(content);
        }

        Collection collection = Zvec.createAndOpen("/path/to/collection", collectionSchema, null);
        collectionSchema.close();
        ```

        ```java  title="插入示例 Document"
        import java.util.ArrayList;
        import java.util.List;
        import org.zvec.binding.*;

        String[][] samples = {
                {"doc_0", "技术", "向量数据库与嵌入表示入门"},
                {"doc_1", "技术", "自然语言处理中的机器学习模型"},
                {"doc_2", "科学", "深度学习与神经网络架构"},
                {"doc_3", "技术", "向量搜索与精确短语匹配"},
                {"doc_4", "科学", "机器学习基础入门"},
        };

        List<Doc> docs = new ArrayList<>();
        for (String[] sample : samples) {
            Doc doc = new Doc();
            doc.setPK(sample[0]);
            doc.addStringField("category", sample[1]);
            doc.addStringField("content", sample[2]);
            docs.add(doc);
        }

        collection.insert(docs);
        Doc.freeDocs(docs);
        ```
      </CodeBlockTab>
    </CodeBlockTabs>
  </Accordion>
</Accordions>

***

## 定义全文检索字段 [#定义全文检索字段]

要对字段启用全文检索，需要添加一个 `FieldSchema` 并将 `FtsIndexParam` 作为其 `index_param`。该字段的数据类型必须为 `STRING`。

<CodeBlockTabs defaultValue="Python" groupId="code-demo">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="Python">
      Python
    </CodeBlockTabsTrigger>

    <CodeBlockTabsTrigger value="Node.js">
      Node.js
    </CodeBlockTabsTrigger>

    <CodeBlockTabsTrigger value="Java">
      Java
    </CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="Python">
    ```python  title="定义全文检索字段" 
    import zvec

    # [!code word:FtsIndexParam]
    fts_field = zvec.FieldSchema(  # [!code highlight]
        name="content",
        data_type=zvec.DataType.STRING,
        nullable=False,
        index_param=zvec.FtsIndexParam(
            tokenizer_name="jieba",   # 使用 Jieba 中文分词器
        ),
    )
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Node.js">
    ```ts  title="定义全文检索字段"
    import { ZVecDataType, ZVecFieldSchema, ZVecIndexType } from "@zvec/zvec";

    const ftsField: ZVecFieldSchema = {  // [!code highlight]
        name: "content",
        dataType: ZVecDataType.STRING,
        nullable: false,
        indexParams: {
            indexType: ZVecIndexType.FTS,
            tokenizerName: "jieba"  // 使用 Jieba 中文分词器
        }
    };
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Java">
    ```java  title="定义全文检索字段"
    // [!code word:createFTS]
    import org.zvec.binding.*;

    FieldSchema ftsField = new FieldSchema("content", DataType.STRING, false, 0);   // [!code highlight]

    try (IndexParams fts = IndexParams.createFTS(
            "jieba",   // 使用 Jieba 中文分词器
            null,
            null)) {
        ftsField.setIndexParams(fts);
    }
    ```
  </CodeBlockTab>
</CodeBlockTabs>

### `FtsIndexParam` 参数 [#ftsindexparam-参数]

下表参数名使用 Python 写法；Node.js 使用驼峰写法（`tokenizerName`、`filters`、`extraParams`），Java 将同样的三个值传给 `IndexParams.createFTS()`。

| 参数               | 类型          | 默认值             | 描述                                                                  |
| ---------------- | ----------- | --------------- | ------------------------------------------------------------------- |
| `tokenizer_name` | `str`       | `"standard"`    | 可选 `"standard"`、`"ngram"`、`"whitespace"` 或 `"jieba"`。详见[分词器](#分词器)。 |
| `filters`        | `list[str]` | `["lowercase"]` | 分词后按顺序应用的 Token 过滤器。详见 [Token 过滤器](#token-过滤器)。                     |
| `extra_params`   | `str`       | `""`            | 分词器和过滤器特定配置的 JSON 字符串。详见各分词器和 Token 过滤器的配置说明。                       |

<Callout className="text-base" type="info">
  Zvec 支持**纯全文检索的 Collection** — 可以创建仅包含文本字段、不包含向量字段的 Collection。
</Callout>

***

## 执行全文检索 [#执行全文检索]

Zvec 提供两种全文检索的查询模式，均通过查询中的 FTS 载荷使用（Python 为 `Query` 中的 `Fts`，Node.js 为 `fts`，Java 为 `VectorQuery` 上的 `FtsPayload`）：

1. **Match String** — 自然语言输入，自动分词
2. **Query String** — 支持布尔运算符的高级表达式语法

### Match String [#match-string]

使用 `match_string` 进行自然语言查询。输入为纯文本，无需任何特殊语法或转义。它会使用该字段配置的分词器进行分词，Token 之间使用默认运算符（默认为 `OR`）组合。

<CodeBlockTabs defaultValue="Python" groupId="code-demo">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="Python">
      Python
    </CodeBlockTabsTrigger>

    <CodeBlockTabsTrigger value="Node.js">
      Node.js
    </CodeBlockTabsTrigger>

    <CodeBlockTabsTrigger value="Java">
      Java
    </CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="Python">
    ```python  title="Match String 查询" 
    from zvec.model.param.query import Fts, Query

    # [!code word:match_string]
    result = collection.query(  # [!code highlight]
        queries=Query(
            field_name="content",
            fts=Fts(match_string="机器学习"),  # [!code highlight]
        ),
        topk=5,
    )
    print(result)
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Node.js">
    ```ts  title="Match String 查询"
    // [!code word:matchString]
    let result = collection.querySync({  // [!code highlight]
        fieldName: "content",
        fts: { matchString: "机器学习" },  // [!code highlight]
        topk: 5
    });
    console.log(result);
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Java">
    ```java  title="Match String 查询"
    // [!code word:setMatchString]
    import java.util.List;
    import org.zvec.binding.*;

    try (VectorQuery query = new VectorQuery();   // [!code highlight]
         FtsPayload fts = new FtsPayload()) {
        query.setFieldName("content");
        fts.setMatchString("机器学习");   // [!code highlight]
        query.setFts(fts);
        query.setTopK(5);

        List<Doc> result = collection.query(query);
        for (Doc doc : result) {
            System.out.println(doc.toDetailString());
        }
        Doc.freeDocs(result);
    }
    ```
  </CodeBlockTab>
</CodeBlockTabs>

使用默认的 `OR` 运算符时，将返回包含"机器"**或**"学习"（或两者都包含）的 Document，按 BM25 相关性评分排序。

### Query String [#query-string]

使用 `query_string` 进行高级查询，支持显式布尔运算符、必需/排除词项和精确短语匹配。

<CodeBlockTabs defaultValue="Python" groupId="code-demo">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="Python">
      Python
    </CodeBlockTabsTrigger>

    <CodeBlockTabsTrigger value="Node.js">
      Node.js
    </CodeBlockTabsTrigger>

    <CodeBlockTabsTrigger value="Java">
      Java
    </CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="Python">
    ```python  title="带运算符的 Query String" 
    from zvec.model.param.query import Fts, Query

    # [!code word:query_string]
    result = collection.query(  # [!code highlight]
        queries=Query(
            field_name="content",
            fts=Fts(query_string='+学习 -神经网络 "向量搜索"'),  # [!code highlight]
        ),
        topk=5,
    )
    print(result)
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Node.js">
    ```ts  title="带运算符的 Query String"
    // [!code word:queryString]
    let result = collection.querySync({  // [!code highlight]
        fieldName: "content",
        fts: { queryString: '+学习 -神经网络 "向量搜索"' },  // [!code highlight]
        topk: 5
    });
    console.log(result);
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Java">
    ```java  title="带运算符的 Query String"
    // [!code word:setQueryString]
    import java.util.List;
    import org.zvec.binding.*;

    try (VectorQuery query = new VectorQuery();   // [!code highlight]
         FtsPayload fts = new FtsPayload()) {
        query.setFieldName("content");
        fts.setQueryString("+学习 -神经网络 \"向量搜索\"");   // [!code highlight]
        query.setFts(fts);
        query.setTopK(5);

        List<Doc> result = collection.query(query);
        Doc.freeDocs(result);
    }
    ```
  </CodeBlockTab>
</CodeBlockTabs>

使用默认的 `OR` 运算符时，文档必须匹配“学习”，并排除匹配“神经网络”的文档。“向量搜索”是可选短语，命中时会计入相关性评分。

<Callout className="text-base" type="warn">
  `query_string` 和 `match_string` **互斥** — 每个 `Fts` 对象中必须且只能提供其中一个。
</Callout>

***

## 查询语法参考 [#查询语法参考]

以下运算符可在 `query_string` 表达式中使用：

| 语法         | 含义                          | 示例                                 |
| ---------- | --------------------------- | ---------------------------------- |
| `term`     | 匹配单个词项                      | `vector`                           |
| `"phrase"` | 匹配精确短语（词序和相邻性）              | `"machine learning"`               |
| `+term`    | 词项**必须**出现在 Document 中      | `+vector`                          |
| `-term`    | 词项**不得**出现在 Document 中      | `-slow`                            |
| `a AND b`  | 两个词项都必须匹配                   | `vector AND search`                |
| `a OR b`   | 任一词项匹配即可                    | `vector OR embedding`              |
| `a NOT b`  | 匹配 `a` 但排除匹配 `b` 的 Document | `learning NOT deep`                |
| `(expr)`   | 分组子表达式                      | `(vector OR embedding) AND search` |
| `+(expr)`  | 分组必须匹配                      | `+(vector OR embedding)`           |
| `-(expr)`  | 分组不得匹配                      | `-(slow AND outdated)`             |

<Callout className="text-base" type="info">
  **运算符优先级**：`AND` / `NOT` 的绑定优先级高于 `OR`。没有显式运算符的相邻词项使用 `default_operator` 设置进行组合（默认为 `OR`）。

  对于混合使用多种运算符的复杂查询，**建议使用 `()` 显式分组**以避免非预期结果。
</Callout>

<Callout className="text-base" type="warn">
  不支持前置否定 — `NOT term` 和单独的 `-term` 都需要至少一个肯定词项。请使用 `a NOT b` 或将 `-term` 与肯定词项组合使用（例如 `a -b`）。
</Callout>

***

## 查询参数 [#查询参数]

下表参数名使用 Python 写法；Node.js 使用驼峰写法（`topk`、`outputFields`），Java 使用对应的 `VectorQuery` setter（`setTopK()`、`setFilter()`、`setOutputFields()`）。

| 参数              | 描述                                          |
| --------------- | ------------------------------------------- |
| `topk`          | 返回评分最高的 Document 数量。                        |
| `filter`        | 可选的类 SQL 布尔表达式，用于限制结果。详见[条件过滤](../filter/)。 |
| `output_fields` | 可选的标量字段名称列表，用于指定结果中包含的字段。如果省略，返回所有标量字段。     |

### 默认运算符 [#默认运算符]

默认情况下，`match_string` 和 `query_string` 中相邻的裸词项使用 `OR` 组合。要改为 `AND`，可通过 `param` 字段传入 `FtsQueryParam`：

<CodeBlockTabs defaultValue="Python" groupId="code-demo">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="Python">
      Python
    </CodeBlockTabsTrigger>

    <CodeBlockTabsTrigger value="Node.js">
      Node.js
    </CodeBlockTabsTrigger>

    <CodeBlockTabsTrigger value="Java">
      Java
    </CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="Python">
    ```python  title="使用 AND 作为默认运算符" 
    import zvec
    from zvec.model.param.query import Fts, Query

    result = collection.query(
        queries=Query(
            field_name="content",
            fts=Fts(match_string="机器学习"),
            param=zvec.FtsQueryParam(default_operator="AND"),  # [!code highlight]
        ),
        topk=5,
    )
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Node.js">
    ```ts  title="使用 AND 作为默认运算符"
    import { ZVecIndexType } from "@zvec/zvec";

    let result = collection.querySync({
        fieldName: "content",
        fts: { matchString: "机器学习" },
        params: {
            indexType: ZVecIndexType.FTS,
            defaultOperator: "AND"  // [!code highlight]
        },
        topk: 5
    });
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Java">
    ```java  title="使用 AND 作为默认运算符"
    import java.util.List;
    import org.zvec.binding.*;

    try (VectorQuery query = new VectorQuery();
         FtsQueryParams params = new FtsQueryParams("AND");   // [!code highlight]
         FtsPayload fts = new FtsPayload()) {
        query.setFieldName("content");
        fts.setMatchString("机器学习");
        query.setFts(fts);
        query.setFtsParams(params);
        query.setTopK(5);

        List<Doc> result = collection.query(query);
        Doc.freeDocs(result);
    }
    ```
  </CodeBlockTab>
</CodeBlockTabs>

设置 `default_operator="AND"` 后，仅返回**同时**包含"机器"**和**"学习"的 Document。

<Callout className="text-base" type="info">
  `query_string` 中的显式运算符（`AND`、`OR`、`+`、`-`）不受 `default_operator` 影响 — 它仅控制相邻裸词项的组合方式。
</Callout>

***

## 结合标量过滤 [#结合标量过滤]

可以将全文检索与[标量过滤](../filter/)结合使用以缩小结果范围：

<CodeBlockTabs defaultValue="Python" groupId="code-demo">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="Python">
      Python
    </CodeBlockTabsTrigger>

    <CodeBlockTabsTrigger value="Node.js">
      Node.js
    </CodeBlockTabsTrigger>

    <CodeBlockTabsTrigger value="Java">
      Java
    </CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="Python">
    ```python  title="全文检索 + 标量过滤" 
    from zvec.model.param.query import Fts, Query

    result = collection.query(
        queries=Query(
            field_name="content",
            fts=Fts(match_string="机器学习"),
        ),
        filter="category = '技术'",  # [!code highlight]
        topk=5,
    )
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Node.js">
    ```ts  title="全文检索 + 标量过滤"
    let result = collection.querySync({
        fieldName: "content",
        fts: { matchString: "机器学习" },
        filter: "category = '技术'",  // [!code highlight]
        topk: 5
    });
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Java">
    ```java  title="全文检索 + 标量过滤"
    import java.util.List;
    import org.zvec.binding.*;

    try (VectorQuery query = new VectorQuery();
         FtsPayload fts = new FtsPayload()) {
        query.setFieldName("content");
        fts.setMatchString("机器学习");
        query.setFts(fts);
        query.setFilter("category = '技术'");   // [!code highlight]
        query.setTopK(5);

        List<Doc> result = collection.query(query);
        Doc.freeDocs(result);
    }
    ```
  </CodeBlockTab>
</CodeBlockTabs>

<Callout className="text-base" type="warn">
  全文检索和向量检索在**单个查询路线**中互斥。同一个 `Query` / `ZVecQuery` 不应同时设置 `fts` 和 `vector` / `id`；如需结合两者，请使用多条查询路线配合重排序，或分别执行查询后在应用层合并结果。
</Callout>

***

## 分词器 [#分词器]

Zvec 提供四种内置分词器，通过 `FtsIndexParam` 为每个字段单独配置。

| 分词器        | 名称             | 描述                                                                                        |
| ---------- | -------------- | ----------------------------------------------------------------------------------------- |
| Standard   | `"standard"`   | 实现 Unicode UAX #29 词边界规则，行为类似 Elasticsearch standard tokenizer。适用于大多数拉丁字母语言。&#x2A;*（默认）** |
| N-gram     | `"ngram"`      | 将文本切成相互重叠的字符片段，用于匹配词的一部分。                                                                 |
| Whitespace | `"whitespace"` | 仅按空白字符（空格、制表符、换行符）拆分文本。保留 Token 内的标点符号。                                                   |
| Jieba      | `"jieba"`      | 基于 [cppjieba](https://github.com/yanyiwu/cppjieba) 的中文分词。支持中英文混合文本。                       |

### Standard 分词器 [#standard-分词器]

默认分词器。它实现了 Unicode UAX #29 词边界规则，行为类似 Elasticsearch standard tokenizer。对于 CJK 表意文字，`standard` 会输出单字 Token；如果需要中文词级检索，通常应使用 `jieba`。

<CodeBlockTabs defaultValue="Python" groupId="code-demo">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="Python">
      Python
    </CodeBlockTabsTrigger>

    <CodeBlockTabsTrigger value="Node.js">
      Node.js
    </CodeBlockTabsTrigger>

    <CodeBlockTabsTrigger value="Java">
      Java
    </CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="Python">
    ```python  title="Standard 分词器" 
    zvec.FtsIndexParam(tokenizer_name="standard", filters=["lowercase"])
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Node.js">
    ```ts  title="Standard 分词器"
    {
        indexType: ZVecIndexType.FTS,
        tokenizerName: "standard",
        filters: ["lowercase"]
    }
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Java">
    ```java  title="Standard 分词器"
    IndexParams.createFTS("standard", new String[]{"lowercase"}, null);
    ```
  </CodeBlockTab>
</CodeBlockTabs>

**配置**（通过 `extra_params` JSON）：

| 参数                 | 类型    | 默认值   | 描述                                                   |
| ------------------ | ----- | ----- | ---------------------------------------------------- |
| `max_token_length` | `int` | `255` | 按 Unicode 码点计数的长度阈值。分词器按此阈值切分长词，取值范围为 1 至 1,048,576。 |

### N-gram 分词器 [#n-gram-分词器]

默认配置下，`ngram` 将 `zvec` 切为 `zv`、`ve` 和 `ec`。因此，搜索 `ve` 可以命中包含 `zvec` 的文档。

| `extra_params` 参数 | 默认值  | 说明                                                                                                 |
| ----------------- | ---- | -------------------------------------------------------------------------------------------------- |
| `ngram_min`       | `2`  | 片段的最小长度，按 Unicode 码点计数，必须为正整数。                                                                     |
| `ngram_max`       | `2`  | 片段的最大长度，可设为 `ngram_min` 或 `ngram_min + 1`。                                                         |
| `token_chars`     | `[]` | 空数组保留所有有效的 UTF-8 字符。可指定要保留的类别，其余字符作为分隔符。可选 `letter`、`digit`、`whitespace`、`punctuation` 和 `symbol`。 |

### Whitespace 分词器 [#whitespace-分词器]

仅在空白字符处拆分文本。适用于需要保留 Token 内标点符号的场景。

<CodeBlockTabs defaultValue="Python" groupId="code-demo">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="Python">
      Python
    </CodeBlockTabsTrigger>

    <CodeBlockTabsTrigger value="Node.js">
      Node.js
    </CodeBlockTabsTrigger>

    <CodeBlockTabsTrigger value="Java">
      Java
    </CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="Python">
    ```python  title="Whitespace 分词器" 
    zvec.FtsIndexParam(tokenizer_name="whitespace", filters=["lowercase"])
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Node.js">
    ```ts  title="Whitespace 分词器"
    {
        indexType: ZVecIndexType.FTS,
        tokenizerName: "whitespace",
        filters: ["lowercase"]
    }
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Java">
    ```java  title="Whitespace 分词器"
    IndexParams.createFTS("whitespace", new String[]{"lowercase"}, null);
    ```
  </CodeBlockTab>
</CodeBlockTabs>

### Jieba 分词器 [#jieba-分词器]

需要按词检索中文或中英混合文本时，选择 `jieba`。分词器默认使用原生库内置的词典和 HMM 模型，因此在 Python、Node.js 和 Java 中都开箱即用，无需额外配置。

<CodeBlockTabs defaultValue="Python" groupId="code-demo">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="Python">
      Python
    </CodeBlockTabsTrigger>

    <CodeBlockTabsTrigger value="Node.js">
      Node.js
    </CodeBlockTabsTrigger>

    <CodeBlockTabsTrigger value="Java">
      Java
    </CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="Python">
    ```python  title="Jieba 分词器" 
    zvec.FtsIndexParam(
        tokenizer_name="jieba",
        filters=["lowercase"],
    )
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Node.js">
    ```ts  title="Jieba 分词器"
    {
        indexType: ZVecIndexType.FTS,
        tokenizerName: "jieba",
        filters: ["lowercase"]
    }
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Java">
    ```java  title="Jieba 分词器"
    IndexParams.createFTS(
            "jieba",
            new String[]{"lowercase"},
            "{\"jieba_dict_dir\": \"/path/to/jieba/dict\"}");
    ```
  </CodeBlockTab>
</CodeBlockTabs>

**配置**（通过 `extra_params` JSON）：

| 参数               | 类型    | 默认值        | 描述                                                                                                                                           |
| ---------------- | ----- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `jieba_dict_dir` | `str` | —          | 存放外部主词典 `jieba.dict.utf8` 和 HMM 模型 `hmm_model.utf8` 的目录。                                                                                     |
| `user_dict_path` | `str` | —          | 用户词典文件路径，用于在当前字段选用的主词典上补充业务词汇。适用于 `search`、`mix` 和 `full` 模式。                                                                                |
| `cut_mode`       | `str` | `"search"` | 分词模式：`"search"`（细粒度，推荐用于搜索）、`"mix"`、`"full"` 或 `"hmm"`。各模式详情请参阅 [cppjieba 文档](https://github.com/yanyiwu/cppjieba?tab=readme-ov-file#usage)。 |

<Callout className="text-base" type="info">
  Jieba 优先使用字段的 `jieba_dict_dir`，其次使用环境变量 `ZVEC_JIEBA_DICT_DIR`。两者均未设置或为空时，使用内置资源。如果指定了外部目录，而当前模式所需的文件不可读，分词器会初始化失败。
</Callout>

## Token 过滤器 [#token-过滤器]

Token 过滤器在分词后按 `filters` 数组顺序应用。索引构建和查询使用同一套过滤器配置。

| 过滤器               | 描述                          |
| ----------------- | --------------------------- |
| `"lowercase"`     | 将 Token 转换为 Unicode 小写。     |
| `"ascii_folding"` | 将 Unicode 字符折叠为 ASCII 等价形式。 |
| `"stemmer"`       | 使用 Snowball 词干提取器归一化词形。     |
| `"code"`          | 为代码标识符生成完整词项和子词。            |

英文文本通常可以使用 `lowercase`、`stemmer` 组合，让大小写和词形变化不影响匹配。类英文文本或包含重音符号的文本还可以加入 `ascii_folding`，以获得重音无关匹配。

### Lowercase 过滤器 [#lowercase-过滤器]

`"lowercase"` 将所有 Token 转换为 Unicode 小写。

### Code 过滤器 [#code-过滤器]

`code` 在分词器输出的每个 Token 内按大小写变化和下划线拆分标识符。**与 `lowercase` 配合使用时，`code` 必须放在前面**，以便在转为小写前识别驼峰和缩写边界。

<CodeBlockTabs defaultValue="Python" groupId="code-demo">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="Python">
      Python
    </CodeBlockTabsTrigger>

    <CodeBlockTabsTrigger value="Node.js">
      Node.js
    </CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="Python">
    ```python  title="为代码字段配置全文索引" 
    import zvec

    code_field = zvec.FieldSchema(
        name="symbol",
        data_type=zvec.DataType.STRING,
        index_param=zvec.FtsIndexParam(
            tokenizer_name="standard",
            filters=["code", "lowercase"],
        ),
    )
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Node.js">
    ```ts  title="为代码字段配置全文索引"
    import { ZVecDataType, ZVecIndexType, type ZVecFieldSchema } from "@zvec/zvec";

    const codeField: ZVecFieldSchema = {
        name: "symbol",
        dataType: ZVecDataType.STRING,
        indexParams: {
            indexType: ZVecIndexType.FTS,
            tokenizerName: "standard",
            filters: ["code", "lowercase"]
        }
    };
    ```
  </CodeBlockTab>
</CodeBlockTabs>

冒号等标点会分隔词项，两侧的字母或数字都可独立检索。仅含符号的 Token 会被过滤。

| 字段内容               | 可检索的词项                                    |
| ------------------ | ----------------------------------------- |
| `getHTTP_response` | `gethttpresponse`、`get`、`http`、`response` |
| `base64Encode`     | `base64encode`、`base64`、`encode`          |
| `__deepcopy__`     | `deepcopy`（只生成一次）                         |
| `abc:80`           | `abc`、`80`                                |
| `___`、`+` 或 `()`   | 无                                         |

例如，`match_string="http"` 可以找到 `getHTTP_response` 和 `getHttpResponse`。在已有字段上启用 `code` 后，需要重建全文索引。

<Callout className="text-base" type="warn">
  启用 `code` 的字段不支持精确短语匹配。在 `query_string` 中使用双引号短语会返回 `InvalidArgument`。
</Callout>

### ASCII Folding 过滤器 [#ascii-folding-过滤器]

`"ascii_folding"` 将 Unicode 字符折叠为 ASCII 等价形式。

### Stemmer 过滤器 [#stemmer-过滤器]

`"stemmer"` 使用 Snowball 词干提取器归一化词形，默认语言为 `"english"`。

<CodeBlockTabs defaultValue="Python" groupId="code-demo">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="Python">
      Python
    </CodeBlockTabsTrigger>

    <CodeBlockTabsTrigger value="Node.js">
      Node.js
    </CodeBlockTabsTrigger>

    <CodeBlockTabsTrigger value="Java">
      Java
    </CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="Python">
    ```python  title="英文文本过滤器组合" 
    zvec.FtsIndexParam(
        tokenizer_name="standard",
        filters=["lowercase", "stemmer"],
        extra_params='{"stemmer_lang": "english"}',
    )
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Node.js">
    ```ts  title="英文文本过滤器组合"
    {
        indexType: ZVecIndexType.FTS,
        tokenizerName: "standard",
        filters: ["lowercase", "stemmer"],
        extraParams: '{"stemmer_lang": "english"}'
    }
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Java">
    ```java  title="英文文本过滤器组合"
    IndexParams.createFTS(
            "standard",
            new String[]{"lowercase", "stemmer"},
            "{\"stemmer_lang\": \"english\"}");
    ```
  </CodeBlockTab>
</CodeBlockTabs>

**Stemmer 配置**（通过 `extra_params` JSON）：

| 参数             | 类型    | 默认值         | 描述                                                                      |
| -------------- | ----- | ----------- | ----------------------------------------------------------------------- |
| `stemmer_lang` | `str` | `"english"` | Snowball 语言或算法名称。例如设置为 `"porter"` 可获得接近 Elasticsearch 默认英文 stemmer 的行为。 |

***

## 约束 [#约束]

<Callout className="text-base" type="warn">
  * 全文检索和向量检索在**单个查询路线**中互斥 — 同一个查询对象（Python `Query`、Node.js `ZVecQuery`、Java `VectorQuery`）不应同时设置 FTS 载荷（`fts` / `FtsPayload`）和查询向量或 Document `id`。
  * `query_string` 和 `match_string` 在单个 FTS 载荷（Python `Fts`、Java `FtsPayload`）中**互斥**。
  * 请在创建 Collection 时定义文本字段。[Schema 变更](../../../collections/schema-evolution/)接口不支持添加、修改或删除全文检索字段。要在已有字符串字段上创建或删除全文索引，可使用 `create_index()` 或 `drop_index()`。
  * 不支持前置否定（`NOT term` 或单独的 `-term`）— 至少需要一个肯定词项。
</Callout>
