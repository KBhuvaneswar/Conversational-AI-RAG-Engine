# AI Engine

### Configure Environment Variables:
    -   Add your secret keys to this file (.env)
        ```
        PINECONE_API_KEY="YOUR_PINECONE_KEY"
        PINECONE_INDEX ="YOUR_PINECONE_INDEX"
        GROQ_API_KEY="YOUR_GROQ_KEY"
        ```

### Running the Service

The AI engine is designed to run as a Docker container.

**Run the Docker Container on a Cloud Server:** 
    -   To start the API server on a cloud server (like AWS EC2), use the `docker run` command with your
    credentials passed as environment variables.

    ```bash
    docker run -d -p 8000:8000 \
    -e PINECONE_API_KEY="<YOUR_PINECONE_KEY>" \
    -e PINECONE_INDEX="<YOUR_PINECONE_INDEX>" \
    -e GROQ_API_KEY="<YOUR_GROQ_KEY>" \
    --name "<YOUR_CONTAINER_NAME>" \
    <your-ecr-repo-uri>:v1
    ```
    * `<YOUR_PINECONE_KEY>`, `<YOUR_PINECONE_INDEX>`, and `<YOUR_GROQ_KEY>` are placeholders for your secret keys.
    * `<your-ecr-repo-uri>` is a placeholder for your Amazon ECR repository URI.

**Access the Interactive Docs:**
    -   To access the API documentation, open your browser and go to `http://<your-server-public-ip>:8000/docs`.


## API Endpoints

### Ingestion

-   **`POST /documents/ingest`**
    -   Receives a PDF file, user_id, and product_id for processing. This request must be sent as multipart/form-data.

    -   **Request Body (Form Fields):**

        "user_id": (string) The ID of the user.  
        "product_id": (string) The ID of the product.  
        "file": (file) The PDF document.  

    -   **Response Body:**
        ```json
        {
            "message": "Document processed and indexed successfully.",
            "num_chunks_ingested": "num_chunks"
        }
        ```

### Querying

-   **`POST /documents/query`**
    -   Receives a user's question and returns a generated answer.
    -   **Request Body:**
        ```json
        {
          "query": "What is the warranty policy?",
          "user_id": "user_abc_123",
          "product_id": "product_abc_123",
          "chat_history": "Optional[List[ChatMessage]]"
        }
        ```
    -   **Response Body:**
        ```json
        {
          "answer": "The product comes with a 2-year limited warranty."
        }
        ```