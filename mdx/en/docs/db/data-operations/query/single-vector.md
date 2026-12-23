# Single Vector (/en/docs/db/data-operations/query/single-vector)





Single-vector search finds documents most similar to a single query embedding. This is the most common search pattern in vector databases.

***

## Prerequisites [#prerequisites]

This guide assumes you have opened a collection and have a `collection` object ready.

<Accordions type="single">
  <Accordion title="Example Collection Setup">
    This example collection contains two vector fields:

    1. **`dense_embedding`** — A 768-dimensional dense vector using cosine metric
    2. **`sparse_embedding`** — A sparse vector using inner product metric

    It also includes two scalar fields (`publish_year` and `category`).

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
        ```python  title="Open a collection" 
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
        ```ts  title="Open a collection"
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
        ```java  title="Open a collection"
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

## Performing Single-Vector Search [#performing-single-vector-search]

To perform a single-vector similarity search, use the `query()` method and provide a single [query specification](../#query).

<Accordions type="multiple">
  <Accordion title="Dense Vector Search Example">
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
        ```python  title="Query with a single vector" 
        import zvec

        result = collection.query(  # [!code highlight]
            queries=zvec.Query(
                field_name="dense_embedding",
                # Dense embeddings are lists of floats
                vector=[0.1] * 768,  # Replace with a real embedding in practice
            ),
            topk=3,
            include_vector=False,  # Do not return the vector embedding
        )
        print(result)
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Node.js">
        ```ts  title="Query with a single vector"
        // Sync
        let result = collection.querySync({   // [!code highlight]
            fieldName: "dense_embedding",
            // Dense embeddings are arrays of floats
            vector: Array(768).fill(0.1), // Replace with a real embedding in practice
            topk: 3,
            includeVector: false  // Do not return the vector embedding
        });
        console.log(result);

        // Async
        let resultAsync = await collection.query({   // [!code highlight]
            fieldName: "dense_embedding",
            // Dense embeddings are arrays of floats
            vector: Array(768).fill(0.1), // Replace with a real embedding in practice
            topk: 3,
            includeVector: false  // Do not return the vector embedding
        });
        console.log(resultAsync);
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Java">
        ```java  title="Query with a single vector"
        import java.util.Arrays;
        import java.util.List;
        import org.zvec.binding.*;

        // Dense embeddings are arrays of floats
        // Replace with a real embedding in practice
        float[] vector = new float[768];
        Arrays.fill(vector, 0.1f);

        try (VectorQuery query = new VectorQuery()) {   // [!code highlight]
            query.setFieldName("dense_embedding");
            query.setQueryVector(vector);
            query.setTopK(3);
            // Do not return the vector embedding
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

  <Accordion title="Sparse Vector Search Example">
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
        ```python  title="Query with a single vector"
        import zvec

        result = collection.query(  # [!code highlight]
            queries=zvec.Query(
                field_name="sparse_embedding",
                # Sparse embeddings are dicts: {dimension_index: weight}
                vector={  # Replace with a real embedding in practice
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
        ```ts  title="Query with a single vector"
        // Sync
        let result = collection.querySync({   // [!code highlight]
            fieldName: "sparse_embedding",
            // Sparse embeddings are objects: {dimension_index: weight}
            vector: { // Replace with a real embedding in practice
                42: 1.25,
                1337: 0.8,
                1999: 0.64,
            },
            topk: 3
        });
        console.log(result);

        // Async
        let resultAsync = await collection.query({   // [!code highlight]
            fieldName: "sparse_embedding",
            // Sparse embeddings are objects: {dimension_index: weight}
            vector: { // Replace with a real embedding in practice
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
      **Not available in Java yet**: `VectorQuery.setQueryVector()` takes a dense `float[]` only, and `MultiQuery` rejects fewer than two sub-queries, so a single sparse-vector query cannot be expressed in Java. Passing a dense array to a sparse field does not raise an error — it silently returns `-0.0` for every score — so do not work around the limitation that way. To search a sparse field from Java, combine it with at least one other sub-query in a `MultiQuery` and set the vector with `SubQuery.setSparseVector(int[], float[])`; see [multi-vector search](../multi-vector/).
    </Callout>
  </Accordion>

  <Accordion title="Query by ID Example">
    <CodeBlockTabs defaultValue="Python">
      <CodeBlockTabsList>
        <CodeBlockTabsTrigger value="Python">
          Python
        </CodeBlockTabsTrigger>
      </CodeBlockTabsList>

      <CodeBlockTab value="Python">
        ```python  title="Query with a single vector"
        import zvec

        result = collection.query(  # [!code highlight]
            queries=zvec.Query(
                field_name="dense_embedding",
                id="book_1",  # Uses the 'dense_embedding' of the document with this ID
            ),
            topk=100,
            include_vector=True,  # Returns the vector embedding
            output_fields=["publish_year"],  # Returns the 'publish_year' field
        )
        print(result)
        ```
      </CodeBlockTab>
    </CodeBlockTabs>

    <Callout className="text-base" type="warn">
      **Not available in Java yet**: `VectorQuery` has no query-by-`id` option, so a query cannot be seeded from an existing document's vector.
    </Callout>
  </Accordion>
</Accordions>

<Callout className="text-base" type="info">
  All queries return a `list[Doc]` containing the **top-k** most similar documents, sorted by relevance score.

  Each `Doc` object includes:

  1. `id`: The document identifier.
  2. `score`: The similarity score.
  3. `vectors`: A map from vector field names to their corresponding embedding values.\
     This is **only populated** if `include_vector=True` is passed in the query.
  4. `fields`: A map from scalar field names to their stored values.\
     By default, **all scalar fields** are returned; this can be restricted using the `output_fields` parameter.

  In Java, queries return a `List<Doc>`. Read the same values with `getPK()`, `getScore()`, `getVectorFP32Field(name)` and the typed scalar getters such as `getStringField(name)` — or print a whole document with `toDetailString()` — then release the results with `Doc.freeDocs()`.
</Callout>

<Accordions type="single">
  <Accordion title="Example Output">
    This example shows results from a query on the `dense_embedding` field with the following settings:

    1. `topk=3:` returns the 3 most similar documents
    2. `include_vector=False` (default): vector embeddings are not returned, so `vectors` is empty
    3. All scalar fields are returned
    4. Cosine distance is used to compute similarity scores — lower scores indicate greater similarity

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

## Parameters [#parameters]

When performing a vector search, the `query()` method accepts two kinds of parameters:

1. **common parameters**, which apply universally regardless of the underlying index type
2. **index-specific parameters**, which allow fine-tuning of search behavior based on the vector index in use

### Common Parameters [#common-parameters]

Parameter names below use the Python spelling; Node.js uses camelCase (`includeVector`, `outputFields`) and Java uses the corresponding `VectorQuery` setters (`setTopK()`, `setIncludeVector()`, `setOutputFields()`, `setFilter()`).

| Parameter        | Description                                                                                                     |
| ---------------- | --------------------------------------------------------------------------------------------------------------- |
| `topk`           | The number of most similar documents to return.                                                                 |
| `include_vector` | If `True`, the returned `Doc` objects include the full vector embeddings (disabled by default for performance). |
| `output_fields`  | An optional list of scalar field names to include in results. If omitted, all scalar fields are returned.       |
| `filter`         | An optional SQL-like boolean expression to restrict results. See [filtered search](../filter/) for details.     |

<Callout className="text-base" type="warn">
  The `reranker` parameter is part of the `query()` interface but &#x2A;*only applies to [multi-vector search](../multi-vector/)**.\
  Do not provide it in single-vector queries.
</Callout>

### Index-Specific Parameters [#index-specific-parameters]

You can fine-tune search behavior by passing index-specific query parameters along with the query: the `param` option of the Python `Query` object, `params` in Node.js, or the matching `VectorQuery` setter in Java (`setHNSWParams()`, `setIVFParams()`, `setIvfRabitqParams()`, `setDiskAnnParams()`, …).

The exact type and structure of these `param` depend on the vector index used for the target vector embedding. If omitted, default values are used.

<Callout className="text-base" type="info">
  Each index type exposes its own set of tunable options at query time. For full details:

  <Cards>
    <Card title="HNSW Query Parameters" href="../../../concepts/vector-index/hnsw-index/#query-time-parameters" icon="<Settings2 className=&#x22;text-purple-300&#x22; />" />

    <Card title="HNSW-RaBitQ Query Parameters" href="../../../concepts/vector-index/hnsw-rabitq-index/#query-time-parameters" icon="<Settings2 className=&#x22;text-purple-300&#x22; />" />

    <Card title="IVF Query Parameters" href="../../../concepts/vector-index/ivf-index/#query-time-parameters" icon="<Settings2 className=&#x22;text-purple-300&#x22; />" />

    <Card title="IVF-RaBitQ Query Parameters" href="../../../concepts/vector-index/ivf-rabitq-index/#query-time-parameters" icon="<Settings2 className=&#x22;text-purple-300&#x22; />" />

    <Card title="DiskANN Query Parameters" href="../../../concepts/vector-index/diskann-index/#query-time-parameters" icon="<Settings2 className=&#x22;text-purple-300&#x22; />" />
  </Cards>
</Callout>

<Callout className="text-base" type="warn">
  Mismatched parameter classes will cause an error. For instance, using `IVFQueryParam` with an HNSW-indexed vector (or vice versa) is not allowed.
</Callout>

<Accordions type="multiple">
  <Accordion title="HNSW Index Example" id="hnsw-example">
    If `dense_embedding` uses an [HNSW](../../../concepts/vector-index/hnsw-index/) index, you can adjust the `ef` parameter like this:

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
        ```python  title="Query with index-specific parameters" 
        import zvec

        result = collection.query(    # [!code highlight]
            queries=zvec.Query(
                field_name="dense_embedding",
                vector=[0.1] * 768,
                param=zvec.HnswQueryParam(ef=600),  # Set ef to a larger value for better recall [!code highlight]
            ),
            topk=10,
        )
        print(result)
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Node.js">
        ```ts  title="Query with index-specific parameters"
        let result = collection.querySync({   // [!code highlight]
            fieldName: "dense_embedding",
            vector: Array(768).fill(0.1),
            params: { indexType: ZVecIndexType.HNSW, ef: 600 }, // Set ef to a larger value for better recall [!code highlight]
            topk: 10
        });
        console.log(result);
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Java">
        ```java  title="Query with index-specific parameters"
        import java.util.Arrays;
        import java.util.List;
        import org.zvec.binding.*;

        float[] vector = new float[768];
        Arrays.fill(vector, 0.1f);

        try (VectorQuery query = new VectorQuery();   // [!code highlight]
             HnswQueryParams params = new HnswQueryParams()) {
            query.setFieldName("dense_embedding");
            query.setQueryVector(vector);
            // Set ef to a larger value for better recall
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

  <Accordion title="HNSW-RaBitQ Index Example" id="hnsw-rabitq-example">
    If `dense_embedding` uses an [HNSW-RaBitQ](../../../concepts/vector-index/hnsw-rabitq-index/) index, you can adjust the `ef` parameter like this:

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
        ```python  title="Query with index-specific parameters" 
        import zvec

        result = collection.query(    # [!code highlight]
            queries=zvec.Query(
                field_name="dense_embedding",
                vector=[0.1] * 768,
                param=zvec.HnswRabitqQueryParam(ef=600),  # Set ef to a larger value for better recall [!code highlight]
            ),
            topk=10,
        )
        print(result)
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Node.js">
        ```ts  title="Query with index-specific parameters"
        let result = collection.querySync({   // [!code highlight]
            fieldName: "dense_embedding",
            vector: Array(768).fill(0.1),
            params: { indexType: ZVecIndexType.HNSW_RABITQ, ef: 600 }, // Set ef to a larger value for better recall [!code highlight]
            topk: 10
        });
        console.log(result);
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Java">
        ```java  title="Query with index-specific parameters"
        import java.util.Arrays;
        import java.util.List;
        import org.zvec.binding.*;

        float[] vector = new float[768];
        Arrays.fill(vector, 0.1f);

        // HNSW-RaBitQ reuses HnswQueryParams; ef is the main query-time knob
        try (VectorQuery query = new VectorQuery();   // [!code highlight]
             HnswQueryParams params = new HnswQueryParams()) {
            query.setFieldName("dense_embedding");
            query.setQueryVector(vector);
            // Set ef to a larger value for better recall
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

  <Accordion title="IVF Index Example" id="ivf-example">
    If `dense_embedding` uses an [IVF](../../../concepts/vector-index/ivf-index/) index, you can adjust the `n_probe` parameter like this:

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
        ```python  title="Query with index-specific parameters" 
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
        ```ts  title="Query with index-specific parameters"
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
        ```java  title="Query with index-specific parameters"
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

  <Accordion title="IVF-RaBitQ Index Example" id="ivf-rabitq-example">
    If `dense_embedding` uses an [IVF-RaBitQ](../../../concepts/vector-index/ivf-rabitq-index/) index, use `nprobe` to control the number of inverted lists scanned:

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
        ```python  title="Query with index-specific parameters" 
        import zvec

        result = collection.query(  # [!code highlight]
            queries=zvec.Query(
                field_name="dense_embedding",
                vector=[0.1] * 768,
                param=zvec.IvfRabitqQueryParam(
                    nprobe=100,  # Scanning more lists generally improves recall [!code highlight]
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
        ```ts  title="Query with index-specific parameters"
        const result = collection.querySync({  // [!code highlight]
            fieldName: "dense_embedding",
            vector: Array(768).fill(0.1),
            params: {
                indexType: ZVecIndexType.IVF_RABITQ,
                nprobe: 100,  // Scanning more lists generally improves recall [!code highlight]
                isUsingRefiner: true,
                scaleFactor: 10.0,
            },
            topk: 10,
        });
        console.log(result);
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Java">
        ```java  title="Query with index-specific parameters"
        import java.util.Arrays;
        import java.util.List;
        import org.zvec.binding.*;

        float[] vector = new float[768];
        Arrays.fill(vector, 0.1f);

        try (VectorQuery query = new VectorQuery();   // [!code highlight]
             IvfRabitqQueryParams params = new IvfRabitqQueryParams()) {
            query.setFieldName("dense_embedding");
            query.setQueryVector(vector);
            // Scanning more lists generally improves recall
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

  <Accordion title="DiskANN Index Example" id="diskann-example">
    If `dense_embedding` uses a [DiskANN](../../../concepts/vector-index/diskann-index/) index, you can adjust the `list_size` parameter like this:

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
        ```python  title="Query with index-specific parameters" 
        import zvec

        result = collection.query(  # [!code highlight]
            queries=zvec.Query(
                field_name="dense_embedding",
                vector=[0.1] * 768,
                param=zvec.DiskAnnQueryParam(list_size=200),  # Larger list_size = higher recall, more disk I/O [!code highlight]
            ),
            topk=10,
        )
        print(result)
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Node.js">
        ```ts  title="Query with index-specific parameters"
        let result = collection.querySync({   // [!code highlight]
            fieldName: "dense_embedding",
            vector: Array(768).fill(0.1),
            params: { indexType: ZVecIndexType.DISKANN, listSize: 200 }, // Larger listSize = higher recall, more disk I/O [!code highlight]
            topk: 10
        });
        console.log(result);
        ```
      </CodeBlockTab>

      <CodeBlockTab value="Java">
        ```java  title="Query with index-specific parameters"
        import java.util.Arrays;
        import java.util.List;
        import org.zvec.binding.*;

        float[] vector = new float[768];
        Arrays.fill(vector, 0.1f);

        try (VectorQuery query = new VectorQuery();   // [!code highlight]
             DiskAnnQueryParams params = new DiskAnnQueryParams()) {
            query.setFieldName("dense_embedding");
            query.setQueryVector(vector);
            // Larger list_size = higher recall, more disk I/O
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

### Query Refinement [#query-refinement]

Refinement re-scores retrieved candidates using reference vectors, improving the ranking after approximate search. It is used by the HNSW-PQ8 example below and the [IVF-RaBitQ example](#ivf-rabitq-example) above.

* `is_using_refiner=True` enables re-scoring of the candidate results.
* `scale_factor` controls how many candidates enter refinement. With `topk=10` and `scale_factor=4`, the search requests approximately 40 candidates, then returns the best 10 after re-scoring. Increasing this value adds candidate-scoring work.

<span id="pq-example" />

Requires **Python SDK 0.8.1 or later**. First run the [HNSW-PQ8 creation example](../../../collections/create/schema/#pq-example), then run this code from the same working directory. It opens `./hnsw_pq` and returns 10 refined results.

<CodeBlockTabs defaultValue="Python" groupId="code-demo">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="Python">
      Python
    </CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="Python">
    ```python  title="Query and refine HNSW-PQ8 results" 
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

Tune `ef` together with `scale_factor` to balance recall and latency. Refinement only reorders retrieved candidates; it cannot recover missing neighbors. See [Product Quantization](../../../concepts/vector-index/quantization/product-quantization/) for the trade-offs.
