# 单向量 (/zh/docs/db/data-operations/query/single-vector)





单向量搜索用于查找与单个查询 Embedding 最相似的 Document。这是向量数据库中最常见的搜索模式。

***

## 前提条件 [#前提条件]

本指南假设你已经打开了一个 Collection，并准备好了一个 `collection` 对象。

<Accordions type="single">
  <Accordion title="示例 Collection 设置">
    此示例 Collection 包含两个向量字段：

    1. **`dense_embedding`** — 768 维稠密向量，使用余弦距离
    2. **`sparse_embedding`** — 稀疏向量，使用内积距离

    它还包含两个标量字段（`publish_year` 和 `category`）。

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
        ```python  title="打开一个 Collection" 
        import zvec

        # [!code word:dense_embedding]
        # [!code word:sparse_embedding]
        collection_schema = zvec.CollectionSchema(  # [!code highlight]
            name="example_collection",
            vectors=[
                zvec.VectorSchema(
                    name="dense_embedding",
                    data_type=zvec.DataType.VECTOR_FP32,
                    dimension=768,
                    index_param=zvec.HnswIndexParam(metric_type=zvec.MetricType.COSINE),
                ),
                zvec.VectorSchema(
                    name="sparse_embedding",
                    data_type=zvec.DataType.SPARSE_VECTOR_FP32,
                    index_param=zvec.HnswIndexParam(metric_type=zvec.MetricType.IP),
                ),
            ],
            fields=[
                zvec.FieldSchema(name="publish_year", data_type=zvec.DataType.INT64),
                zvec.FieldSchema(name="category", data_type=zvec.DataType.ARRAY_STRING),
            ],
        )

        collection = zvec.open(path="/path/to/collection")  # [!code highlight]
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Node.js">
        ```ts  title="打开一个 Collection"
        import { ZVecCollection, ZVecCollectionSchema, ZVecDataType, ZVecIndexType, ZVecMetricType, ZVecOpen } from "@zvec/zvec";

        // [!code word:dense_embedding]
        // [!code word:sparse_embedding]
        const collectionSchema: ZVecCollectionSchema = new ZVecCollectionSchema({   // [!code highlight]
            name: "example_collection",
            vectors: [
                {
                    name: "dense_embedding",
                    dataType: ZVecDataType.VECTOR_FP32,
                    dimension: 768,
                    indexParams: { indexType: ZVecIndexType.HNSW, metricType: ZVecMetricType.COSINE }
                },
                {
                    name: "sparse_embedding",
                    dataType: ZVecDataType.SPARSE_VECTOR_FP32,
                    indexParams: { indexType: ZVecIndexType.HNSW, metricType: ZVecMetricType.IP }
                }
            ],
            fields: [
                {
                    name: "publish_year",
                    dataType: ZVecDataType.INT64
                },
                {
                    name: "category",
                    dataType: ZVecDataType.ARRAY_STRING
                }
            ]
        });

        const collection: ZVecCollection = ZVecOpen("/path/to/collection");   // [!code highlight]
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Java">
        ```java  title="打开一个 Collection"
        // [!code word:dense_embedding]
        // [!code word:sparse_embedding]
        import org.zvec.binding.*;

        CollectionSchema collectionSchema = new CollectionSchema("example_collection");   // [!code highlight]

        try (FieldSchema denseEmbedding = new FieldSchema("dense_embedding", DataType.VECTOR_FP32, false, 768);
             IndexParams hnsw = IndexParams.createHNSW(MetricType.COSINE, 16, 200)) {
            denseEmbedding.setIndexParams(hnsw);
            collectionSchema.addField(denseEmbedding);
        }

        try (FieldSchema sparseEmbedding = new FieldSchema("sparse_embedding", DataType.SPARSE_VECTOR_FP32, false, 0);
             IndexParams hnsw = IndexParams.createHNSW(MetricType.IP, 16, 200)) {
            sparseEmbedding.setIndexParams(hnsw);
            collectionSchema.addField(sparseEmbedding);
        }

        try (FieldSchema publishYear = new FieldSchema("publish_year", DataType.INT64, true, 0)) {
            collectionSchema.addField(publishYear);
        }

        try (FieldSchema category = new FieldSchema("category", DataType.ARRAY_STRING, true, 0)) {
            collectionSchema.addField(category);
        }

        Collection collection = Zvec.open("/path/to/collection", null);   // [!code highlight]
        ```
      </CodeBlockTab>
    </CodeBlockTabs>
  </Accordion>
</Accordions>

***

## 执行单向量搜索 [#执行单向量搜索]

要执行单向量相似度搜索，请使用 `query()` 方法并提供一个[查询规范](../#query)。

<Accordions type="multiple">
  <Accordion title="稠密向量搜索示例">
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
        ```python  title="使用单个向量查询" 
        import zvec

        result = collection.query(  # [!code highlight]
            queries=zvec.Query(
                field_name="dense_embedding",
                # 稠密 Embedding 是浮点数列表
                vector=[0.1] * 768,  # 实际使用时请替换为真实的 Embedding
            ),
            topk=3,
            include_vector=False,  # 不返回向量 Embedding
        )
        print(result)
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Node.js">
        ```ts  title="使用单个向量查询"
        // 同步版本
        let result = collection.querySync({   // [!code highlight]
            fieldName: "dense_embedding",
            // 稠密 Embedding 是浮点数数组
            vector: Array(768).fill(0.1), // 实际使用时请替换为真实的 Embedding
            topk: 3,
            includeVector: false  // 不返回向量 Embedding
        });
        console.log(result);

        // 异步版本
        let resultAsync = await collection.query({   // [!code highlight]
            fieldName: "dense_embedding",
            // 稠密 Embedding 是浮点数数组
            vector: Array(768).fill(0.1), // 实际使用时请替换为真实的 Embedding
            topk: 3,
            includeVector: false  // 不返回向量 Embedding
        });
        console.log(resultAsync);
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Java">
        ```java  title="使用单个向量查询"
        import java.util.Arrays;
        import java.util.List;
        import org.zvec.binding.*;

        // 稠密 Embedding 是浮点数数组
        // 实际使用时请替换为真实的 Embedding
        float[] vector = new float[768];
        Arrays.fill(vector, 0.1f);

        try (VectorQuery query = new VectorQuery()) {   // [!code highlight]
            query.setFieldName("dense_embedding");
            query.setQueryVector(vector);
            query.setTopK(3);
            // 不返回向量 Embedding
            query.setIncludeVector(false);

            List<Doc> result = collection.query(query);
            for (Doc doc : result) {
                System.out.println(doc.toDetailString());
            }
            Doc.freeDocs(result);
        }
        ```
      </CodeBlockTab>
    </CodeBlockTabs>
  </Accordion>

  <Accordion title="稀疏向量搜索示例">
    <CodeBlockTabs defaultValue="Python">
      <CodeBlockTabsList>
        <CodeBlockTabsTrigger value="Python">
          Python
        </CodeBlockTabsTrigger>

        <CodeBlockTabsTrigger value="Node.js">
          Node.js
        </CodeBlockTabsTrigger>
      </CodeBlockTabsList>

      <CodeBlockTab value="Python">
        ```python  title="使用单个向量查询"
        import zvec

        result = collection.query(  # [!code highlight]
            queries=zvec.Query(
                field_name="sparse_embedding",
                # 稀疏 Embedding 是字典：{维度索引: 权重}
                vector={  # 实际使用时请替换为真实的 Embedding
                    42: 1.25,
                    1337: 0.8,
                    1999: 0.64,
                },
            ),
            topk=3,
        )
        print(result)
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Node.js">
        ```ts  title="使用单个向量查询"
        // 同步
        let result = collection.querySync({   // [!code highlight]
            fieldName: "sparse_embedding",
            // 稀疏 Embedding 的格式为 {维度索引: 权重}
            vector: { // 实际使用时请替换为真实的 Embedding
                42: 1.25,
                1337: 0.8,
                1999: 0.64,
            },
            topk: 3
        });
        console.log(result);

        // 异步
        let resultAsync = await collection.query({   // [!code highlight]
            fieldName: "sparse_embedding",
            // 稀疏 Embedding 的格式为 {维度索引: 权重}
            vector: { // 实际使用时请替换为真实的 Embedding
                42: 1.25,
                1337: 0.8,
                1999: 0.64,
            },
            topk: 3
        });
        console.log(resultAsync);
        ```
      </CodeBlockTab>
    </CodeBlockTabs>

    <Callout className="text-base" type="warn">
      **Java 暂不支持**：`VectorQuery.setQueryVector()` 只接受稠密的 `float[]`，而 `MultiQuery` 要求至少 2 个子查询，因此无法在 Java 中表达单个稀疏向量查询。把稠密数组传给稀疏字段并不会报错，只会让每个结果的分数都静默变成 `-0.0`，所以不要用这种方式绕过限制。要在 Java 中检索稀疏字段，请在 `MultiQuery` 中将它与至少一个其他子查询组合，并用 `SubQuery.setSparseVector(int[], float[])` 设置向量；参见[多向量搜索](../multi-vector/)。
    </Callout>
  </Accordion>

  <Accordion title="按 ID 查询示例">
    <CodeBlockTabs defaultValue="Python">
      <CodeBlockTabsList>
        <CodeBlockTabsTrigger value="Python">
          Python
        </CodeBlockTabsTrigger>
      </CodeBlockTabsList>

      <CodeBlockTab value="Python">
        ```python  title="使用单个向量查询"
        import zvec

        result = collection.query(  # [!code highlight]
            queries=zvec.Query(
                field_name="dense_embedding",
                id="book_1",  # 使用该 ID 对应 Document 的 'dense_embedding'
            ),
            topk=100,
            include_vector=True,  # 返回向量 Embedding
            output_fields=["publish_year"],  # 返回 'publish_year' 字段
        )
        print(result)
        ```
      </CodeBlockTab>
    </CodeBlockTabs>

    <Callout className="text-base" type="warn">
      **Java 暂不支持**：`VectorQuery` 没有按 `id` 查询的选项，因此无法用已有 Document 的向量作为查询起点。
    </Callout>
  </Accordion>
</Accordions>

<Callout className="text-base" type="info">
  所有查询都返回一个 `list[Doc]`，包含 **top-k** 个最相似的 Document，按相关性评分排序。

  每个 `Doc` 对象包括：

  1. `id`：Document 标识符。
  2. `score`：相似度评分。
  3. `vectors`：向量字段名称到对应 Embedding 值的映射。\
     仅在查询中传入 `include_vector=True` 时才会填充。
  4. `fields`：标量字段名称到存储值的映射。\
     默认返回**所有标量字段**；可通过 `output_fields` 参数限制返回的字段。

  Java 中查询返回 `List<Doc>`。可通过 `getPK()`、`getScore()`、`getVectorFP32Field(name)` 以及 `getStringField(name)` 等类型化 getter 读取相同的值，也可以用 `toDetailString()` 一次性打印整个 Document；读取完成后使用 `Doc.freeDocs()` 释放结果。
</Callout>

<Accordions type="single">
  <Accordion title="输出示例">
    此示例展示了对 `dense_embedding` 字段进行查询的结果，设置如下：

    1. `topk=3`：返回 3 个最相似的 Document
    2. `include_vector=False`（默认）：不返回向量 Embedding，因此 `vectors` 为空
    3. 返回所有标量字段
    4. 使用余弦距离计算相似度评分 — 评分越低表示越相似

    $$
    \textcolor{#2563eb}{
      d_{\text{cosine}} = 1 - \frac{\mathbf{a} \cdot \mathbf{b}}{\|\mathbf{a}\| \|\mathbf{b}\|}
    }
    $$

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
        ```json  
        [{
          "id": "book_16",    // [!code highlight]
          "score": 0.12152397632598877,
          "fields": {
            "publish_year": 1866,
            "category": [
              "technology",
              "romance"
            ]
          },
          "vectors": null
        }, {
          "id": "book_69",    // [!code highlight]
          "score": 0.12367439270019531,
          "fields": {
            "publish_year": 1919,
            "category": [
              "art",
              "fiction"
            ]
          },
          "vectors": null
        }, {
          "id": "book_24",    // [!code highlight]
          "score": 0.12455785274505615,
          "fields": {
            "publish_year": 1874,
            "category": [
              "romance",
              "politics"
            ]
          },
          "vectors": null
        }]
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Node.js">
        ```json
        [
          {
            id: 'book_16',    // [!code highlight]
            score: 0.12152397632598877,
            vectors: {},
            fields: { publish_year: 1866, category: [Array] }
          },
          {
            id: 'book_69',    // [!code highlight]
            score: 0.12367439270019531,
            vectors: {},
            fields: { publish_year: 1919, category: [Array] }
          },
          {
            id: 'book_24',    // [!code highlight]
            score: 0.12455785274505615,
            vectors: {},
            fields: { publish_year: 1874, category: [Array] }
          }
        ]
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Java">
        ```text
        [op:0, doc_id: 0, score: 0.121524, pk: book_16, fields: 2]{"publish_year": 1866, "category": ["technology", "romance"]}
        [op:0, doc_id: 1, score: 0.123674, pk: book_69, fields: 2]{"publish_year": 1919, "category": ["art", "fiction"]}
        [op:0, doc_id: 2, score: 0.124558, pk: book_24, fields: 2]{"publish_year": 1874, "category": ["romance", "politics"]}
        ```
      </CodeBlockTab>
    </CodeBlockTabs>
  </Accordion>
</Accordions>

## 参数 [#参数]

执行向量搜索时，`query()` 方法接受两类参数：

1. **通用参数**，无论底层索引类型如何都适用
2. **索引特定参数**，允许根据使用的向量索引微调搜索行为

### 通用参数 [#通用参数]

下表参数名使用 Python 写法；Node.js 使用驼峰写法（`includeVector`、`outputFields`），Java 使用对应的 `VectorQuery` setter（`setTopK()`、`setIncludeVector()`、`setOutputFields()`、`setFilter()`）。

| 参数               | 描述                                                   |
| ---------------- | ---------------------------------------------------- |
| `topk`           | 返回最相似 Document 的数量。                                  |
| `include_vector` | 如果为 `True`，返回的 `Doc` 对象包含完整的向量 Embedding（默认禁用以提升性能）。 |
| `output_fields`  | 可选的标量字段名称列表，用于指定结果中包含的字段。如果省略，返回所有标量字段。              |
| `filter`         | 可选的类 SQL 布尔表达式，用于限制结果。详见[过滤搜索](../filter/)。          |

<Callout className="text-base" type="warn">
  `reranker` 参数是 `query()` 接口的一部分，但&#x2A;*仅适用于[多向量搜索](../multi-vector/)**。\
  请勿在单向量查询中提供该参数。
</Callout>

### 索引特定参数 [#索引特定参数]

你可以随查询一起传递索引特定的查询参数来微调搜索行为：Python 使用 `Query` 对象的 `param` 选项，Node.js 使用 `params`，Java 使用对应的 `VectorQuery` setter（`setHNSWParams()`、`setIVFParams()`、`setIvfRabitqParams()`、`setDiskAnnParams()` 等）。

这些 `param` 的确切类型和结构取决于目标向量 Embedding 所使用的向量索引。如果省略，将使用默认值。

<Callout className="text-base" type="info">
  每种索引类型在查询时都有其自己的可调选项。完整详情请参阅：

  <Cards>
    <Card title="HNSW 查询参数" href="../../../concepts/vector-index/hnsw-index/#索引查询参数" icon="<Settings2 className=&#x22;text-purple-300&#x22; />" />

    <Card title="HNSW-RaBitQ 查询参数" href="../../../concepts/vector-index/hnsw-rabitq-index/#索引查询参数" icon="<Settings2 className=&#x22;text-purple-300&#x22; />" />

    <Card title="IVF 查询参数" href="../../../concepts/vector-index/ivf-index/#索引查询参数" icon="<Settings2 className=&#x22;text-purple-300&#x22; />" />

    <Card title="IVF-RaBitQ 查询参数" href="../../../concepts/vector-index/ivf-rabitq-index/#索引查询参数" icon="<Settings2 className=&#x22;text-purple-300&#x22; />" />

    <Card title="DiskANN 查询参数" href="../../../concepts/vector-index/diskann-index/#索引查询参数" icon="<Settings2 className=&#x22;text-purple-300&#x22; />" />
  </Cards>
</Callout>

<Callout className="text-base" type="warn">
  参数类不匹配会导致错误。例如，对 HNSW 索引的向量使用 `IVFQueryParam`（或反之）是不允许的。
</Callout>

<Accordions type="multiple">
  <Accordion title="HNSW 索引示例" id="hnsw-example">
    如果 `dense_embedding` 使用 [HNSW](../../../concepts/vector-index/hnsw-index/) 索引，你可以像这样调整 `ef` 参数：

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
        ```python  title="使用索引特定参数查询" 
        import zvec

        result = collection.query(    # [!code highlight]
            queries=zvec.Query(
                field_name="dense_embedding",
                vector=[0.1] * 768,
                param=zvec.HnswQueryParam(ef=600),  # 设置更大的 ef 值以获得更好的 Recall [!code highlight]
            ),
            topk=10,
        )
        print(result)
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Node.js">
        ```ts  title="使用索引特定参数查询"
        let result = collection.querySync({   // [!code highlight]
            fieldName: "dense_embedding",
            vector: Array(768).fill(0.1),
            params: { indexType: ZVecIndexType.HNSW, ef: 600 }, // 设置更大的 ef 值以获得更好的 Recall [!code highlight]
            topk: 10
        });
        console.log(result);
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Java">
        ```java  title="使用索引特定参数查询"
        import java.util.Arrays;
        import java.util.List;
        import org.zvec.binding.*;

        float[] vector = new float[768];
        Arrays.fill(vector, 0.1f);

        try (VectorQuery query = new VectorQuery();   // [!code highlight]
             HnswQueryParams params = new HnswQueryParams()) {
            query.setFieldName("dense_embedding");
            query.setQueryVector(vector);
            // 设置更大的 ef 值以获得更好的 Recall
            params.setEf(600);   // [!code highlight]
            query.setHNSWParams(params);
            query.setTopK(10);

            List<Doc> result = collection.query(query);
            Doc.freeDocs(result);
        }
        ```
      </CodeBlockTab>
    </CodeBlockTabs>
  </Accordion>

  <Accordion title="HNSW-RaBitQ 索引示例" id="hnsw-rabitq-example">
    如果 `dense_embedding` 使用 [HNSW-RaBitQ](../../../concepts/vector-index/hnsw-rabitq-index/) 索引，你可以像这样调整 `ef` 参数：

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
        ```python  title="使用索引特定参数查询" 
        import zvec

        result = collection.query(    # [!code highlight]
            queries=zvec.Query(
                field_name="dense_embedding",
                vector=[0.1] * 768,
                param=zvec.HnswRabitqQueryParam(ef=600),  # 设置更大的 ef 值以获得更好的 Recall [!code highlight]
            ),
            topk=10,
        )
        print(result)
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Node.js">
        ```ts  title="使用索引特定参数查询"
        let result = collection.querySync({   // [!code highlight]
            fieldName: "dense_embedding",
            vector: Array(768).fill(0.1),
            params: { indexType: ZVecIndexType.HNSW_RABITQ, ef: 600 }, // 设置更大的 ef 值以获得更好的 Recall [!code highlight]
            topk: 10
        });
        console.log(result);
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Java">
        ```java  title="使用索引特定参数查询"
        import java.util.Arrays;
        import java.util.List;
        import org.zvec.binding.*;

        float[] vector = new float[768];
        Arrays.fill(vector, 0.1f);

        // HNSW-RaBitQ 复用 HnswQueryParams，ef 是查询阶段的主要调节参数
        try (VectorQuery query = new VectorQuery();   // [!code highlight]
             HnswQueryParams params = new HnswQueryParams()) {
            query.setFieldName("dense_embedding");
            query.setQueryVector(vector);
            // 设置更大的 ef 值以获得更好的 Recall
            params.setEf(600);   // [!code highlight]
            query.setHNSWParams(params);
            query.setTopK(10);

            List<Doc> result = collection.query(query);
            Doc.freeDocs(result);
        }
        ```
      </CodeBlockTab>
    </CodeBlockTabs>
  </Accordion>

  <Accordion title="IVF 索引示例" id="ivf-example">
    如果 `dense_embedding` 使用 [IVF](../../../concepts/vector-index/ivf-index/) 索引，你可以像这样调整 `n_probe` 参数：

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
        ```python  title="使用索引特定参数查询" 
        import zvec

        result = collection.query(  # [!code highlight]
            queries=zvec.Query(
                field_name="dense_embedding",
                vector=[0.1] * 768,
                param=zvec.IVFQueryParam(nprobe=100),   # [!code highlight]
            ),
            topk=10,
        )
        print(result)
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Node.js">
        ```ts  title="使用索引特定参数查询"
        let result = collection.querySync({   // [!code highlight]
            fieldName: "dense_embedding",
            vector: Array(768).fill(0.1),
            params: { indexType: ZVecIndexType.IVF, nprobe: 100 }, // [!code highlight]
            topk: 10
        });
        console.log(result);
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Java">
        ```java  title="使用索引特定参数查询"
        import java.util.Arrays;
        import java.util.List;
        import org.zvec.binding.*;

        float[] vector = new float[768];
        Arrays.fill(vector, 0.1f);

        try (VectorQuery query = new VectorQuery();   // [!code highlight]
             IvfQueryParams params = new IvfQueryParams()) {
            query.setFieldName("dense_embedding");
            query.setQueryVector(vector);
            params.setNprobe(100);   // [!code highlight]
            query.setIVFParams(params);
            query.setTopK(10);

            List<Doc> result = collection.query(query);
            Doc.freeDocs(result);
        }
        ```
      </CodeBlockTab>
    </CodeBlockTabs>
  </Accordion>

  <Accordion title="IVF-RaBitQ 索引示例" id="ivf-rabitq-example">
    如果 `dense_embedding` 使用 [IVF-RaBitQ](../../../concepts/vector-index/ivf-rabitq-index/) 索引，你可以通过 `nprobe` 调节扫描的倒排列表数：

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
        ```python  title="使用索引特定参数查询" 
        import zvec

        result = collection.query(  # [!code highlight]
            queries=zvec.Query(
                field_name="dense_embedding",
                vector=[0.1] * 768,
                param=zvec.IvfRabitqQueryParam(
                    nprobe=100,  # 扫描更多列表通常能提高 Recall [!code highlight]
                    is_using_refiner=True,
                    scale_factor=10.0,
                ),
            ),
            topk=10,
        )
        print(result)
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Node.js">
        ```ts  title="使用索引特定参数查询"
        const result = collection.querySync({  // [!code highlight]
            fieldName: "dense_embedding",
            vector: Array(768).fill(0.1),
            params: {
                indexType: ZVecIndexType.IVF_RABITQ,
                nprobe: 100,  // 扫描更多列表通常能提高 Recall [!code highlight]
                isUsingRefiner: true,
                scaleFactor: 10.0,
            },
            topk: 10,
        });
        console.log(result);
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Java">
        ```java  title="使用索引特定参数查询"
        import java.util.Arrays;
        import java.util.List;
        import org.zvec.binding.*;

        float[] vector = new float[768];
        Arrays.fill(vector, 0.1f);

        try (VectorQuery query = new VectorQuery();   // [!code highlight]
             IvfRabitqQueryParams params = new IvfRabitqQueryParams()) {
            query.setFieldName("dense_embedding");
            query.setQueryVector(vector);
            // 扫描更多列表通常能提高 Recall
            params.setNprobe(100);   // [!code highlight]
            params.setIsUsingRefiner(true);
            params.setScaleFactor(10.0f);
            query.setIvfRabitqParams(params);
            query.setTopK(10);

            List<Doc> result = collection.query(query);
            Doc.freeDocs(result);
        }
        ```
      </CodeBlockTab>
    </CodeBlockTabs>
  </Accordion>

  <Accordion title="DiskANN 索引示例" id="diskann-example">
    如果 `dense_embedding` 使用 [DiskANN](../../../concepts/vector-index/diskann-index/) 索引，你可以像这样调整 `list_size` 参数：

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
        ```python  title="使用索引特定参数查询" 
        import zvec

        result = collection.query(  # [!code highlight]
            queries=zvec.Query(
                field_name="dense_embedding",
                vector=[0.1] * 768,
                param=zvec.DiskAnnQueryParam(list_size=200),  # 更大的 list_size = 更高 Recall、更多磁盘 I/O [!code highlight]
            ),
            topk=10,
        )
        print(result)
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Node.js">
        ```ts  title="使用索引特定参数查询"
        let result = collection.querySync({   // [!code highlight]
            fieldName: "dense_embedding",
            vector: Array(768).fill(0.1),
            params: { indexType: ZVecIndexType.DISKANN, listSize: 200 }, // 更大的 listSize = 更高 Recall、更多磁盘 I/O [!code highlight]
            topk: 10
        });
        console.log(result);
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Java">
        ```java  title="使用索引特定参数查询"
        import java.util.Arrays;
        import java.util.List;
        import org.zvec.binding.*;

        float[] vector = new float[768];
        Arrays.fill(vector, 0.1f);

        try (VectorQuery query = new VectorQuery();   // [!code highlight]
             DiskAnnQueryParams params = new DiskAnnQueryParams()) {
            query.setFieldName("dense_embedding");
            query.setQueryVector(vector);
            // 更大的 list_size = 更高 Recall、更多磁盘 I/O
            params.setListSize(200);   // [!code highlight]
            query.setDiskAnnParams(params);
            query.setTopK(10);

            List<Doc> result = collection.query(query);
            Doc.freeDocs(result);
        }
        ```
      </CodeBlockTab>
    </CodeBlockTabs>
  </Accordion>
</Accordions>

### 查询精排 [#查询精排]

精排会使用参考向量重新计算已召回候选的分数，改善近似检索后的排序。下方的 HNSW-PQ8 示例和上方的 [IVF-RaBitQ 示例](#ivf-rabitq-example)都使用了精排。

* `is_using_refiner=True` 用于开启候选结果的重新打分。
* `scale_factor` 控制进入精排的候选数量。例如 `topk=10`、`scale_factor=4` 时，检索会请求约 40 个候选，重新打分后返回最优的 10 条。增大此值会增加候选打分开销。

<span id="pq-example" />

需要 **Python SDK 0.8.1 或更高版本**。先运行 [HNSW-PQ8 创建示例](../../../collections/create/schema/#pq-example)，再在同一工作目录下运行以下代码。它会打开 `./hnsw_pq` 并返回 10 条精排结果。

<CodeBlockTabs defaultValue="Python" groupId="code-demo">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="Python">
      Python
    </CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="Python">
    ```python  title="查询并精排 HNSW-PQ8 结果" 
    import zvec

    collection = zvec.open("./hnsw_pq")
    try:
        results = collection.query(
            zvec.Query(
                field_name="embedding",
                vector=[0.1] * 128,
                param=zvec.HnswQueryParam(
                    ef=100,
                    is_using_refiner=True,  # [!code highlight]
                    scale_factor=4,  # [!code highlight]
                ),
            ),
            topk=10,
        )
        print([(doc.id, doc.score) for doc in results])
    finally:
        collection.close()
    ```
  </CodeBlockTab>
</CodeBlockTabs>

结合 `ef` 调整 `scale_factor`，以权衡召回率和延迟。精排仅对已召回候选重新排序，无法找回未进入候选集的近邻。相关权衡参见[乘积量化（PQ）](../../../concepts/vector-index/quantization/product-quantization/)。
