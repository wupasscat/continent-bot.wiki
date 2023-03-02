# Self-Hosting with Docker
https://hub.docker.com/r/wupasscat/continentbot

|Contents
--- |
|[Docker run](#docker-run)
|[Docker compose](#docker-compose)

## Docker run
### Prerequisites:
- Docker ([install guide](https://docs.docker.com/engine/install/))
- Discord application with bot ([create one here](https://discord.com/developers/applications))
```docker
docker run -d --name continent-bot \
    -e DISCORD_TOKEN=discord bot token \
    -e CENSUS_API_KEY=s:example \
    -e GUILD_IDS= \
    wupasscat/continentbot:latest
```
### Environment Variables:
- `DISCORD_TOKEN` found in the "Bot" section of your Discord application
- `CENSUS_API_KEY` Daybreak Games Census API service ID  
    >**Note:**  
    >You can use the default value `s:example` for testing but you will be limited to 10 requests per minute.  
    >It is recommended that you apply for a service ID [here](https://census.daybreakgames.com/#devSignup)
- `GUILD_IDS` The ID of the Discord servers the bot will be in.  
    >**Note:**  
    >You can leave this blank if you want the bot's commands to work in all servers but you may have to wait up to 1 hour before you can use them.

<br />

***

<br />

## Docker compose
### Prerequisites:
- Docker ([install guide](https://docs.docker.com/engine/install/))
- Docker compose ([install guide](https://docs.docker.com/compose/install/))
- Discord application with bot ([create one here](https://discord.com/developers/applications))  

From [docker-compose.yml](https://github.com/wupasscat/continent-bot/blob/main/docker-compose.yml):
```docker
version: '3.4'
services:
    continentbot:
        container_name: continent-bot
        environment:
            - DISCORD_TOKEN=discord bot token
            - CENSUS_API_KEY=s:example
            - GUILD_IDS=None
        image: 'wupasscat/continentbot:latest'
```
### Environment Variables:
- `DISCORD_TOKEN` found in the "Bot" section of your Discord application
- `CENSUS_API_KEY` Daybreak Games Census API service ID  
    >**Note:**  
    >You can use the default value `s:example` for testing but you will be limited to 10 requests per minute.  
    >It is recommended that you apply for a service ID [here](https://census.daybreakgames.com/#devSignup)
- `GUILD_IDS` The ID of the Discord servers the bot will be in.  
    >**Note:**  
    >You can leave this blank if you want the bot's commands to work in all servers but you may have to wait up to 1 hour before you can use them.

<br />

***

<br />

## Unraid
### Prerequisites:
- Unraid Community Apps (CA) plugin ([install guide](https://forums.unraid.net/topic/38582-plug-in-community-applications/))

[Template support thread](https://forums.unraid.net/topic/135184-support-wupasscats-template-repository)

More coming soon