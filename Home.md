Configuration:
for running traefik on different port you have to change:

for **traefik proxy**
in file
[./traefik/docker-compose.yml](/traefik/docker-compose.yml)<br>
`ports:`
      `- target: 90`
        `published: 90`
in file
traefik\config\traefik.toml

`[entryPoints.http]`
    `address = ":90"`



for **traefik dashboard**<br>
in file
traefik\config\traefik.toml

`[entryPoints.dashboard]`
    `address = ":8090"`

in file
[./traefik/docker-compose.yml](/traefik/docker-compose.yml)<br>
`ports:`
      `- target: 8090`
      `- published: 8090`
        
