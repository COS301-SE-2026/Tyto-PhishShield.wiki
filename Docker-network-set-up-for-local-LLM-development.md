To develop with the local LLM, the LLM compose project is kept in a separate file in order to keep development independent of the LLM especially when working on a local machine.

In order to allow the LLM to communicate with our LLM-service a docker network is required.
To create a docker network use the following command: `docker network create local-llm`