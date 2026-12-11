# Data Modeling (/en/docs/db/concepts/data-modeling)







In Zvec, data is organized into **collections** and **documents**.

***

## Collections [#collections]

A **collection** is a named container for [documents](#documents) — similar to a **table** in a relational database system such as MySQL, where each **document** represents a **row** in a table. A collection is where you store, organize, and query your data.

Every collection is governed by a **schema** that defines the scalar fields and vectors it contains, along with their [types](#data-types) and [indexing settings](#indexes).

<img alt="Collection example" src="__img0" />

**All documents within a collection conform to the same schema**.

<Callout className="text-base" type="success">
  The collection schema in Zvec is **dynamic**: you can add or remove scalar fields and vectors at any time without recreating the collection.
</Callout>

<Callout className="text-base" type="error">
  **No cross-collection queries**: Joins, unions, or multi-collection searches are **not supported**. Design your data model accordingly.
</Callout>

### Why Use Collections? [#why-use-collections]

Collections provide **isolation** by ensuring that each use case operates with its own dedicated schema and index configuration. This separation prevents interference between unrelated use cases and allows each to evolve independently.

For example:

* A **Retrieval-Augmented Generation (RAG) collection** might store text embeddings together with metadata — such as title, section, source URL, and last-updated timestamp.
* An **image search collection** could hold high-dimensional image embeddings along with associated fields like image ID, file path, or caption.

### Persistence [#persistence]

* **Each collection is persisted independently on disk in its own dedicated directory**, providing isolation between different use cases.

* Each collection is **self-contained within its directory**. This means you can relocate a collection's directory and Zvec will still be able to open it when provided with the correct path.

***

## Documents [#documents]

A document is the fundamental unit of data storage — think of it as a single record or row in a relational database table. Each document lives inside a [collection](#collections) and must conform to that collection's schema.

### Structure of a Document [#structure-of-a-document]

A document is a **structured** object composed of three core components.

* 🔑 `id`: A unique string identifier for the document, cannot be changed after insertion
* 📐 `vectors`: A named set of vectors
* 🗂️ `fields`: A named set of scalar (non-vector) fields, which can include strings, numbers, booleans, or arrays of these types

### Example Document [#example-document]

<Accordions type="single">
  <Accordion title="Example">
    This document belongs to a collection with a schema that defines:

    1. Two dense vector: `vector_1` (4-dimensional) and `vector_2` (6-dimensional)
    2. One sparse vector: `vector_3`
    3. Scalar fields: `category` (string), `price` (integer), and `languages` (array of strings)

    ```json
    {
      // Unique identifier for this document
      // [!code word:id]
      "id": "my_doc_123",

      // A named set of vectors
      // [!code word:vectors]
      "vectors": {
        // A 4-dimensional dense vector, represented as a list
        "vector_1": [ 0.1, 0.2, 0.3, 0.4 ],

        // A 6-dimensional dense vector, represented as a list
        "vector_2": [ -0.6, -0.5, -0.4, -0.3, -0.2, -0.1 ],

        // A sparse vector, represented as a map
        "vector_3": { 11: 0.02, 37: 0.41, 1701: 0.13 }
      },

      // A named set of scalar fields
      // [!code word:fields]
      "fields": {
        "category": "music",  // A string field

        "price": 99,          // A numeric field

        "languages": [ "English", "Chinese", "Korean" ]   // An array field
      }
    }
    ```
  </Accordion>
</Accordions>

<Callout className="text-base" type="info">
  **All fields must conform to their declared types in the schema**. Vectors must exactly match the specified type (dense or sparse) and dimensionality (e.g., a 768-dimensional dense vector cannot accept a 512-dimensional vector).
</Callout>

<Callout className="text-base" type="idea">
  Once inserted, documents can be updated via [`upsert()`](../../data-operations/upsert/) or partial [`update()`](../../data-operations/update/) operations, but all modifications must still adhere to the collection's schema constraints.
</Callout>

***

## Data Types [#data-types]

Zvec uses a strongly typed schema system based on the `DataType` enumeration. The supported types fall into two categories:

1. **Scalar types** — strings, integers, floats, booleans, and arrays of these types
2. **Vector types** — dense or sparse numeric representations for vector embeddings

<Callout className="text-base" type="info">
  **Type safety is enforced at ingestion**: every field within a document must strictly conform to its declared `DataType`.
</Callout>

### Scalar Types [#scalar-types]

* Elementary Types

  | `STRING` | `BOOL` | `INT32` | `INT64` | `UINT32` | `UINT64` | `FLOAT` | `DOUBLE` |
  | -------- | ------ | ------- | ------- | -------- | -------- | ------- | -------- |

* Array Types

  | `ARRAY_STRING` | `ARRAY_BOOL` | `ARRAY_INT32` | `ARRAY_INT64` | `ARRAY_UINT32` | `ARRAY_UINT64` | `ARRAY_FLOAT` | `ARRAY_DOUBLE` |
  | -------------- | ------------ | ------------- | ------------- | -------------- | -------------- | ------------- | -------------- |

  <Callout className="text-base" type="warn">
    Arrays cannot contain mixed types or nested structures. All elements must match the declared array element type.
  </Callout>

### Vector Types [#vector-types]

* [Dense Vector](../vector-embedding/#dense-vectors): represented as fixed-length numeric arrays, e.g., `[0.1, -0.5, ..., 0.9]`

  | `VECTOR_FP16` | `VECTOR_FP32` | `VECTOR_INT8` |
  | ------------- | ------------- | ------------- |

* [Sparse Vector](../vector-embedding/#sparse-vectors): represented as maps from integer indices to float values, e.g., `{ 42: 0.85, 1024: 0.13 }`

  | `SPARSE_VECTOR_FP32` | `SPARSE_VECTOR_FP16` |
  | -------------------- | -------------------- |

***

## Indexes [#indexes]

Indexes accelerate data retrieval beyond basic storage of scalar fields and vectors. In Zvec:

* **Every vector field must be indexed** using an appropriate [vector index](../vector-index/) to enable similarity search.
* **Scalar fields are optionally indexed** — but you should build [inverted indexes](../inverted-index/) on any scalar field you plan to use in filtering queries (e.g., `WHERE category = 'music'`).

You can define indexes at [collection creation](../../collections/create/) by specifying `index_param` in the schema for each field or vector.\
Alternatively, you can add indexes after collection creation by calling [`create_index()`](../../collections/schema-evolution/#create-an-index) dynamically — no data re-ingestion required.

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
    ```python  title="Create a collection" 
    import zvec

    # Define the collection schema with one scalar field and one vector field, both
    # configured with indexes via "index_param".
    # [!code word:index_param]
    schema = zvec.CollectionSchema(   # [!code highlight]
        name="my_collection",
        fields=[
            zvec.FieldSchema(
                name="price",
                data_type=zvec.DataType.INT32,
                index_param=zvec.InvertIndexParam(enable_range_optimization=True),
            ),
        ],
        vectors=[
            zvec.VectorSchema(
                name="vector",
                data_type=zvec.DataType.VECTOR_FP32,
                dimension=256,
                index_param=zvec.HnswIndexParam(metric_type=zvec.MetricType.COSINE),
            ),
        ],
    )

    collection = zvec.create_and_open(path="/path/to/my/collection", schema=schema)   # [!code highlight]
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Node.js">
    ```ts  title="Create a collection"
    import { ZVecCollectionSchema, ZVecCreateAndOpen, ZVecDataType, ZVecIndexType, ZVecMetricType } from "@zvec/zvec";

    // Define the collection schema with one scalar field and one vector field, both
    // configured with indexes via "indexParams".
    // [!code word:indexParams]
    const schema = new ZVecCollectionSchema(  // [!code highlight]
        {
            name: "my_collection",
            fields: [
                {
                    name: "price",
                    dataType: ZVecDataType.INT32,
                    indexParams: { indexType: ZVecIndexType.INVERT, enableRangeOptimization: true }
                }
            ],
            vectors: [
                {
                    name: "vector",
                    dataType: ZVecDataType.VECTOR_FP32,
                    dimension: 256,
                    indexParams: { indexType: ZVecIndexType.HNSW, metricType: ZVecMetricType.COSINE }
                }
            ],
        }
    );

    const collection = ZVecCreateAndOpen("/path/to/my/collection", schema);   // [!code highlight]
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Java">
    ```java  title="Create a collection"
    import org.zvec.binding.*;

    // Define the collection schema with one scalar field and one vector field
    // [!code word:setIndexParams]
    CollectionSchema schema = new CollectionSchema("my_collection");   // [!code highlight]

    try (FieldSchema price = new FieldSchema("price", DataType.INT32, true, 0);
         IndexParams invert = IndexParams.createInvert(true, false)) {
        price.setIndexParams(invert);
        schema.addField(price);
    }

    try (FieldSchema vector = new FieldSchema("vector", DataType.VECTOR_FP32, false, 256);
         IndexParams hnsw = IndexParams.createHNSW(MetricType.COSINE, 16, 200)) {
        vector.setIndexParams(hnsw);
        schema.addField(vector);
    }

    Collection collection = Zvec.createAndOpen("/path/to/my/collection", schema, null);   // [!code highlight]
    schema.close();
    ```
  </CodeBlockTab>
</CodeBlockTabs>
