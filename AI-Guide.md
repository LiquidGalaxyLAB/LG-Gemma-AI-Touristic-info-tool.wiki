In this Section, I will go Through a detailed documentation about all the challanges I faced in my AI-integration and my approach in solving them, as well as some of the technologies I used.

<br>

## What is Langchain

LangChain is a powerful framework designed to streamline the development of applications that utilize large language models (LLMs). It offers tools and abstractions that simplify integrating LLMs into a variety of tasks, including natural language processing, conversational AI, and data extraction. By providing components like chains, agents, and prompts, LangChain allows developers to build complex, multi-step workflows and applications with minimal effort.

### Langchain has the following architecture:

![](https://python.langchain.com/v0.2/svg/langchain_stack_062024_dark.svg)

- _**Langchain:**_ This contains the previous release to avoid breakage of apps that was developed by the previous version.

- _**Langchain Community**_: An ecosystem of third-party integrations encompassing various components for LangChain applications. This ecosystem offers a wide range of options, including Model providers, Vector stores, Agent tooling and retrievals. 

- _**Langchain Core:**_ The core building blocks of LangChain. It provides fundamental abstractions for constructing LLM applications.

- _**LangSmith:**_ acts as a unified DevOps platform for LangChain applications, streamlining development, collaboration, testing, and deployment. “BEST FOR DEBUGGING!”

- _**LangServe:**_ simplifies LangChain application deployment by transforming them into REST APIs. This enables remote user interaction via a standard web interface or integration within mobile apps like Flutter!

### Some main components:

- _**Models:**_ This component interacts with various LLM models, allowing you to integrate different models into your LangChain apps.

- _**Prompts:**_ Prompts are essentially instructions or queries that you provide to the LLM model. LangChain offers functionalities to construct and manage prompts effectively. 

- _**Output parsers:**_ LangChain's output parsers transform raw LLM responses into structured data, making them easier to integrate and use in downstream applications. (i.e. Parsing into Json or KML structure)

- _**Chains:**_ Chains represent sequences of predefined steps that guide the interaction with the LLM model. They offer a structured approach to LLM interaction.

- _**Agents:**_ Agents are decision-making components within LangChain. They can analyze the outputs from the LLM model and determine subsequent actions or prompts.(i.e. Search Engines, Web Scraping, API integration, Calculator integration)

- _**Embeddings and Vector Stores:**_ This component allows you to incorporate custom data and leverage vector representations for various tasks within - LangChain.(i.e. Qdrant, Faiss, ChromaDB, Pinecone)

- _**Retrieval Strategies:**_ Retrieval strategies deal with how LangChain retrieves relevant information from external sources, such as databases or documents. (So the model can now answer you any question you want about your OWN data!)

### Flutter Integration

There is also a flutter package of [langchain-flutter](https://pub.dev/packages/langchain) available for seamless integration with flutter. However, it is still under development.

<br>


## Gemini vs Gemma

Gemini and Gemma are two Google large language models that serve different purposes within the realm of AI.

Gemini is a more advanced and versatile model, designed for complex tasks and capable of handling a wide range of queries with improved accuracy and reduced hallucinations. It's optimized for real-time applications, making it suitable for scenarios requiring quick responses and high reliability.

Gemma, on the other hand, is an earlier model that, while functional, may not perform as well in terms of speed or accuracy compared to Gemini. Gemma was often used for foundational tasks but has since been largely succeeded by Gemini due to the latter's enhanced capabilities.

My project initially relied on the Gemma model, which was specifically tailored to run locally. To achieve this, I used Ollama, LangChain, and LangServe in Python, and I also implemented a Docker image to facilitate hosting on any server. However, due to Gemma's very slow response time on a limited-resource GPU, we transitioned to the Gemini API towards the end of the project. For this integration, I also utilized the LangChain Flutter package.


<br>


## Docker user-guide for running Gemma Locally

<br>

### Docker Prerequisites for running Gemma locally

- You should have at least 8GB VRAM for the Gemma 9b model to run smoothly 
- You should have a Good GPU, or else it would take alot of time to show the response. For example a GPU GTX 1660TI usually responsed within 6-8 minutes response time.

<br>

> If you do not have a good GPU or no GPU at all, do not try to run this, otherwise your PC will crash!!!!!!!!!!!!!!!!

<br>

### Docker Manual for running Gemma locally

1. Allow the firewall to access port 8085: 

```bash
sudo firewall-cmd --add-port=8085/tcp --permanent
```
```bash
sudo firewall-cmd --reload
```

2. Check if Nvidia Driver is installed and install if not

Check if Nvidia Driver Exists:

```bash
nvidia-smi
```

Installing Nvidia Driver if not:
```bash
sudo dnf install kernel-devel-$(uname -r) kernel-headers-$(uname -r)
```
```bash
sudo dnf install https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm
```
```bash
sudo dnf config-manager --add-repo https://developer.download.nvidia.com/compute/cuda/repos/rhel9/x86_64/cuda-rhel9.repo
```
```bash
sudo dnf module install nvidia-driver:latest-dkms
```
```bash
sudo dnf install cuda-toolkit
```

3. Install the Nvidia Cuda Toolkit:

```bash
curl -s -L https://nvidia.github.io/libnvidia-container/stable/rpm/nvidia-container-toolkit.repo | sudo tee /etc/yum.repos.d/nvidia-container-toolkit.repo
```
```bash
sudo yum install -y nvidia-container-toolkit
```
```bash
sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml
```

4. Configure docker to use the GPU
```bash
sudo nvidia-ctk runtime configure --runtime=docker
```
```bash
sudo systemctl restart docker
```

5. Pull the image

```bash
docker pull mahinour/gemma9b-ai-touristic-tool:latest  
```

6. Run the container with enabling the GPU and using a volume for the Ollama Models
```bash
docker run --gpus=all -v ollama:/root/.ollama -p 8085:8085 mahinour/gemma9b-ai-touristic-tool 
```

If you reached this step, Congratulations you can now use Gemma locally on your machine!


Some of the source links:
- https://docs.nvidia.com/ai-enterprise/deployment-guide-rhel-with-kvm/0.1.0/podman.html 
- https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html
- https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/cdi-support.html 

<br>

## Creating a dockerfile with Ollama from a `technical aspect`

To be able to use Ollama Inside a docker Image, you have to do the following:

- Add the installation command in the dockerfile
```
RUN apt-get update \
    && curl https://ollama.com/install.sh | sh \
    && apt-get autoremove -y \
    && apt-get clean -y \
    && rm -rf /var/lib/apt/lists/*
```

- Add a volume to save you pulled models by setting up Ollama directory:
```
ENV OLLAMA_MODELS=/root/.ollama
```

- Pull the models in the start script:
```
RUN echo '#!/bin/bash\nollama serve &\nsleep 5\nollama pull gemma2:9b-instruct-q4_K_M\nollama pull nomic-embed-text:v1.5\npython3 /app/app.py' > /app/start.sh \
    && chmod +x /app/start.sh
```

<br>


## Docker Issues & Challenges from a `technical aspect`

One of the main challenges I encountered was realizing the need to open firewall access to the port and ensure that both the NVIDIA driver and toolkit were installed for Docker to detect the GPU.

While the container worked well on my local machine, it often didn't perform as expected on the AI server at Lleida Lab. To resolve this and gain better insights for debugging, I attempted to replicate the environment of the Liquid Galaxy AI server on my machine. 

<br>

## Ollama with Langchain for running Local Models

To run the Gemma model locally with LangChain and leverage its chaining mechanism, I found that the most effective solution was through Ollama. Initially, I attempted to use TensorFlow and Hugging Face, but LangChain's integration with these platforms wasn't fully supported specifically for Gemma locally, leading to several issues. This is why I ultimately chose Ollama to run my models locally with LangChain. Fortunately, Langchain supported Ollama, which made it much easier for this integration to occur.

To achieve this, all you need to do is [download Ollama](https://ollama.com/) on your machine, pull your models then you can easily integrate those lines in your code:

```python
llm = Ollama(model="gemma2:9b-instruct-q4_K_M", num_ctx=8192)
embeddings = OllamaEmbeddings(model='nomic-embed-text:v1.5', num_ctx=8192, show_progress=True)
```

Check out the [Ollama official guide](https://github.com/ollama/ollama) for more information!

<br>

## RAG (Retrieval Augment Generation)
+webscraping

## Prompt Engineering


## Real-life Stream of models responses


## Output Parsers and its Challenges


## Langserve and FastAPI for deployment


