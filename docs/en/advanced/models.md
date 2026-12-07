# Choosing Your Model

For more advanced uses, it is possible to compare image vectorization models. The one used by default by Panoptic's similarity plugin is OpenAI's CLIP model (when they were still Open).
But there are other models that will offer a different vectorial representation and that can be more or less effective depending on the datasets. Some of them are directly integrated into the similarity plugin:

- Mobilenet: model with average performance but much lighter in terms of computation, good for use on a machine with low CPU power, does not allow text/image similarity.
- CLIP: Panoptic's default model, good performance and runs relatively fast on most machines, allows text/image similarity.
- SIGLIP: heavier model than CLIP, but achieving better performance in text/image similarity, vectors will take much longer to compute on an average machine.
- DINOSv2: heavier model than CLIP, supposed to have better performance on visual similarity, does not allow text/image similarity.

## Creating New Vectors

In order to test these different models, you need to generate the vectors associated with that model, so go to the project settings:

![Alt text](../images/params_projets01.webp)

- Then go to Vectors > Create new vectors.
- Choose the name of the model you want to use, in the example below SIGLIP.
- Confirm by pressing Create and the calculation should start in a few seconds.

![Alt text](../images/create_vectors.webp)

!!! note

    It is also possible to check the "greyscale" option before pressing "Create" if you wish to ignore the color of the images. This can be useful, for example, in a corpus containing black and white images and others in color, if you do not want color to be a determining criterion for what is represented in the image.

!!! note

    If for any reason the vector calculation is interrupted, it can be restarted by pressing the following button:
    ![Alt text](../images/restart_vector_compute.webp)

## Using a Remote Model Through an API

Instead of computing the vectors on your own machine, the similarity plugin can ask an embedding server for them, running locally or on another machine (for example a server with a graphics card). This lets you use models too heavy for your computer, or models that are not in the list above.

Supported servers are [llama.cpp](https://github.com/ggml-org/llama.cpp) (`llama-server`, and tools built on it such as Unsloth Studio) and [vLLM](https://docs.vllm.ai/). The server must provide the `/v1/embeddings` route and run an embedding model that handles both images and text.

### Configuring the API

Go to the settings (gear icon) > Plugins > PanopticML, and fill in the base settings:

- `api_enabled`: check it to enable the API.
- `api_url`: server address, for example `http://127.0.0.1:8080`. An address ending in `/v1` or `/v1/embeddings` also works.
- `api_key`: API key if the server requires one, otherwise leave empty.
- `api_format`: `auto` detects llama.cpp and otherwise uses the vLLM format. You can force `llama.cpp` or `vllm` if detection gets it wrong.
- `api_batch_size`: images sent per request (llama.cpp only, vLLM takes one image per request).
- `api_parallel_requests`: requests sent at the same time.

Confirm with Apply, then click "Test the embedding API". The test embeds a text and an image: on success it shows the detected format, the model used and the vector size, otherwise the server's error message.

### Creating Vectors With the API

- In Vectors > Add a vector type, choose the `PanopticML.create_api_vector_type` function.
- `model`: model name as the server knows it. If left empty, the first model the server lists is used.
- `image_size`: size in pixels of the long side of the images sent (768 by default, aspect ratio kept). A larger value keeps more detail but makes the computation slower.
- `greyscale`: same as for the other models.
- Confirm with Create.

These vectors are then used like any others, including for text similarity: search texts are embedded by the server too.

!!! warning

    Images are sent to the server. With a remote server they leave your machine: keep this in mind for sensitive corpora.

!!! note

    While the API is disabled, vectors of this type are not computed, neither on demand nor when new images are imported. Text search also needs the server to embed the search text.

!!! note

    All vectors of one type must come from the same model. If you change the model loaded on the server, create a new vector type.


## Using Vectors

Once generated, the new vectors are not used by default. As other vectors (CLIP for example) remain available, you must choose which vectors you want to use when executing an action.

Thus, in any Panoptic similarity action, clustering, visual similarity, textual similarity, group recommendation, it is always possible to specify which vectors to use:

- When executing a function, click on vec_type and choose the vectors you have just generated:

![Alt text](../images/select_vector.webp)
