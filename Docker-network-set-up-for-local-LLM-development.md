To develop with the local LLM, the LLM compose project is kept in a separate file in order to keep development independent of the LLM especially when working on a local machine.

In order to allow the LLM to communicate with our LLM-service a docker network is required.

To create the docker network use the following command: `docker network create local-llm`.

Then to run the system use: `pnpm dc:up`.

(Please note that if none of the backend services are built locally the services may not run properly.)<br>
To run the backend services properly ensure you have run the following before `pnpm dc:up`: `pnpm build:backend` or for a specific service `pnpm build:<service>`.

To run the local LLM container use: `pnpm dc:up:ollama`.

If the container says that it does not have any available models run: `docker exec -it ollama ollama pull gemma2:2b`.

Note that only the LLM-service can communicate with the local LLM container since only that service is on the same docker network.

To stop everything run: `pnpm dc:down:ollama` and then `pnpm dc:down`.