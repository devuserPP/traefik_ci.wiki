Configuration:
for running traefik on different port you have to change:

## for traefik proxy<BR>
in file<BR>
[/traefik/docker-compose.yml](https://github.com/devuserPP/traefik_ci/blob/master/traefik/docker-compose.yml)<br>
`ports:`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      ###  `    - target: 90`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;       `    - published: 90`<BR>

in file<BR>
[/traefik/config/traefik.toml](https://github.com/devuserPP/traefik_ci/blob/master/traefik/config/traefik.toml)<br>
`[entryPoints.http]`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      `     address = ":90"`



## for traefik dashboard<br>
in file
[/traefik/docker-compose.yml](https://github.com/devuserPP/traefik_ci/blob/master/traefik/docker-compose.yml)<br>
`ports:`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      `- target: 8090`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      `- published: 8090`<br>

in file<br>
[/traefik/config/traefik.toml](https://github.com/devuserPP/traefik_ci/blob/master/traefik/config/traefik.toml)<br>
`[entryPoints.dashboard]`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      `address = ":8090"`<br>


        
