# Installation

### Running with Jar file
You can run Komf using jar file [latest release](https://github.com/Snd-R/komf/releases)
to launch jar file you'll need to run the following command

`java -jar komf-x.y.z.jar <path to config>`

where <path to config> should be replaced with actual path to config file 

## Docker

### Compose
``` yml
version: "3.7"
services:
  komf:
    image: sndxr/komf:latest
    container_name: komf
    ports:
      - "8085:8085"
    user: "1000:1000"
    environment: # optional env config
      - KOMF_KOMGA_BASE_URI=http://komga:8080
      - KOMF_KOMGA_USER=admin@example.org
      - KOMF_KOMGA_PASSWORD=admin
      - KOMF_KAVITA_BASE_URI=http://kavita:5000
      - KOMF_KAVITA_API_KEY=16707507-d05d-4696-b126-c3976ae14ffb
      - KOMF_LOG_LEVEL=INFO
    volumes:
      - /path/to/config:/config #path to directory with application.yml and database file
    restart: unless-stopped
```