# DevOps-AI-agent
DevOps AI agent: User question → Llama decides what tool to use → Python runs Docker/Kubernetes command → result goes back to Llama → Llama explains the result.



Ollama CLI commands:
Command	Purpose	Example
ollama --version	Show installed version	ollama --version
ollama serve	Start the Ollama server (usually starts automatically)	ollama serve
ollama list	List downloaded models	ollama list
ollama pull <model>	Download a model	ollama pull llama3.2
ollama run <model>	Run a model interactively	ollama run llama3.2
ollama ps	Show currently running models	ollama ps
ollama stop <model>	Stop a running model	ollama stop llama3.2
ollama rm <model>	Delete a downloaded model	ollama rm llama3.2
ollama cp <source> <new>	Copy a model	ollama cp llama3.2 my-llama
ollama show <model>	Display model details	ollama show llama3.2
ollama create	Create a custom model from a Modelfile	ollama create mymodel -f Modelfile
ollama push	Push a model to the Ollama registry	ollama push username/mymodel
ollama help	Show all commands	ollama help

#Communication with AI agent about pods, containers, logs etc.
![alt text](image.png)


![alt text](image-1.png)