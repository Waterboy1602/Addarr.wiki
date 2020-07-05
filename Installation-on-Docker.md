1. `docker-compose pull` (or `docker pull waterboy1602/addarr`)
2. Rename the provided `config_example.yaml` to `config.yaml` and set the values to your configuration.
3. Then you can use the provided docker-compose file to run the bot using the command `docker-compose up -d`

> *Note*: If you want the Addarr log file to be saved on your host system, then add a log folder to the end of the `volumes` section of `docker-compose.yml`, for example:  
> `- ./logs:/app/logs:rw` (don't foget to create a `logs` subfolder where docker-compose.yml is located).

To update your docker image to the latest version of Addarr, run the following commands:

* `docker-compose pull`
* `docker-compose down`
* `docker-compose up -d`

All the credits for the docker setup go to [@tedvdb](https://github.com/tedvdb), [@schoentoon](https://github.com/schoentoon), and [@toddrob99](https://github.com/toddrob99).