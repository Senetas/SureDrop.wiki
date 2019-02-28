SureDrop is a containerised application composed of multiple services deployed in a [docker stack](https://docs.docker.com/v17.12/compose/bundles/). A stack is a collection of services that make up an application in a specific environment. Uninstalling SureDrop is very easy and involves just the following three steps:
- First open a powershell admin console in your server.
- Run the command `docker stack rm suredrop`. This will remove the `suredrop` stack. Services, networks, and secrets associated with the application will be removed.
- Run the command `docker volume prune -f`. This will remove all local volumes not used by at least one container and the -f flag will suppress the prompt for confirmation.

That's it! It's simple, quick and effective. 