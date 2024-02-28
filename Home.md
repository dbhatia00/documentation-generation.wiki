# USER DOCUMENTATION GENERATION:

Documentation is difficult to write and keep up to date. The goal of this project is to provide a more reasonable initial JavaDoc using LLMs and other tools.

## Specification
* The initial implementation of our project will be a web app that, when provided with a github link, generates a confluence page describing what the app does based on classes/methods within.
* The confluence pages shall follow the same file structure as the source code and shall have a one to one mapping. Each page shall describe the source code at the functional level, ensuring that the source code is covered to an acceptable level.
* The application shall utilize a Retrieval-Augmented Generation (RAG) backend to construct the documentation
* The application shall integrate Github Actions such that a push to main in a hypothetical target repository would trigger a regeneration of the confluence page. This will ensure that the documentation remains up to date

## Current Architecture

The architecture of the project will be as shown below:

![](https://github.com/dbhatia00/documentation-generation/blob/main/documentation/architecture.png)


### Frontend
1. The frontend for this project is implemented in React because of its simplicity
2. The UI of the website will remain basic with an input field for the URL of the repository and a button to generate the confluence pages
3. The root generated page will be displayed to the user after the completion of the process

### Backend
1. The backend framework most suitable for this project is Flask (Python) because interfacing with the RAG is simplest with python. It is also very lightweight when compared with its counterpart i.e, Django
2. The backend would also be using the repositories API to fetch the repository and then publish data to the pages. 

### Database
1. The project would be making repeated access to the database and hence SQL was chosen ensuring structured approach to storing / cleaning data
2. Cleaning the database will also be integrated with the frontend and backend systems described above

### LLM Integration
1. We will be using langchain and llama_index for this project as it perfectly fits our needs
2. Utilizations of OpenAI's gpt-3.5 and gpt-4 is also necessary

### Regenerating Docs
1. We would be utilizing Github Actions tools to invoke a CI/CD pipeline
2. This pipeline can be integrated with our application
3. On a push to the main branch of the repository, we can have our codebase build a new series of documentation

## Prototype

Here are the few images on how the system will work:

![](https://github.com/dbhatia00/documentation-generation/blob/main/documentation/prototype.png)

![](https://github.com/dbhatia00/documentation-generation/blob/main/documentation/prototype2.png)

![](https://github.com/dbhatia00/documentation-generation/blob/main/documentation/prototype3.png)
