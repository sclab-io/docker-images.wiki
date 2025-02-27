### download global-bundle.pem
~~~bash
wget https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem
~~~

### common.env update
change MONGO_URL 

### docker-compose.yml update
~~~yaml
services:
  mail:
    container_name: mail
    hostname: mail
    image: "bytemark/smtp"
    restart: always
    networks:
      - sclab-network
  
  redis:
    container_name: redis
    hostname: redis
    image: "bitnami/redis:7.4.1"
    restart: always
    environment:
      - ALLOW_EMPTY_PASSWORD=yes
#      - ALLOW_EMPTY_PASSWORD=no
#      - REDIS_ALLOW_REMOTE_CONNECTIONS=yes
#      - REDIS_PASSWORD=changeThisRedisPassword
#      - REDIS_DISABLE_COMMANDS=FLUSHDB,FLUSHALL
    logging:
      driver: "json-file"
      options:
        max-size: "20m"
        max-file: "10"
    networks:
      - sclab-network

  qdrant:
    container_name: qdrant
    hostname: qdrant
    image: "qdrant/qdrant:v1.13.2"
    restart: always
    volumes:
      - ./data/qdrant:/qdrant/storage
    logging:
      driver: "json-file"
      options:
        max-size: "20m"
        max-file: "10"
    networks:
      - sclab-network
#    environment:
#      - QDRANT__SERVICE__HOST=0.0.0.0
#      - QDRANT__SERVICE__API_KEY=changeThisQdrantApiKey

  webapp:
    hostname: webapp
    image: "873379329511.dkr.ecr.ap-northeast-2.amazonaws.com/sclabio/onpremise-webapp:latest"
    restart: always
    ports:
      - "80"
      #- "443"
    volumes:
      - ./data/global-bundle.pem:/data/global-bundle.pem
      - ./data/webapp:/data
      - ./data/webapp/logs:/data/logs
      - ./data/webapp/files:/data/files
      - ./jwt:/data/jwt
      - ./cert:/data/cert
    env_file:
      - ./common.env
      - ./webapp.env
    environment:
      - METEOR_SETTINGS=${METEOR_SETTINGS}
    logging:
      driver: "json-file"
      options:
        max-size: "20m"
        max-file: "10"
    depends_on:
      - redis
      - qdrant
    networks:
      - sclab-network

  gis-process:
    container_name: gis-process
    hostname: gis-process
    image: "873379329511.dkr.ecr.ap-northeast-2.amazonaws.com/sclabio/onpremise-gis-process:latest"
    restart: always
    volumes:
      - ./data/global-bundle.pem:/data/global-bundle.pem
      - ./data/gis-process/logs:/data/logs
    env_file:
      - ./common.env
      - ./gis-process.env
    environment:
      - METEOR_SETTINGS=${METEOR_SETTINGS}
    logging:
      driver: "json-file"
      options:
        max-size: "20m"
        max-file: "10"
    depends_on:
      - redis
      - webapp
    networks:
      - sclab-network
  
  mqtt-client:
    container_name: mqtt-client
    hostname: mqtt-client
    image: "873379329511.dkr.ecr.ap-northeast-2.amazonaws.com/sclabio/onpremise-mqtt-client:latest"
    restart: always
    volumes:
      - ./data/global-bundle.pem:/data/global-bundle.pem
      - ./data/mqtt-client/logs:/data/logs
    env_file:
      - ./common.env
      - ./mqtt-client.env
    environment:
      - METEOR_SETTINGS=${METEOR_SETTINGS}
    logging:
      driver: "json-file"
      options:
        max-size: "20m"
        max-file: "10"
    depends_on:
      - redis
      - webapp
    networks:
      - sclab-network
      
  mqtt-broker:
    container_name: mqtt-broker
    hostname: mqtt-broker
    image: "873379329511.dkr.ecr.ap-northeast-2.amazonaws.com/sclabio/onpremise-mqtt-broker:latest"
    restart: always
    ports:
      - "8883:8883"
      - "8888:8888"
    volumes:
      - ./data/global-bundle.pem:/data/global-bundle.pem
      - ./data/mqtt-broker/logs:/data/logs
      - ./cert:/data/cert
      - ./jwt:/data/jwt
    env_file:
      - ./common.env
      - ./mqtt-broker.env
    environment:
      - METEOR_SETTINGS=${METEOR_SETTINGS}
    logging:
      driver: "json-file"
      options:
        max-size: "20m"
        max-file: "10"
    depends_on:
      - redis
      - webapp
    networks:
      - sclab-network
      
  kafka-client:
    container_name: kafka-client
    hostname: kafka-client
    image: "873379329511.dkr.ecr.ap-northeast-2.amazonaws.com/sclabio/onpremise-kafka-client:latest"
    restart: always
    volumes:
      - ./data/global-bundle.pem:/data/global-bundle.pem
      - ./data/kafka-client/logs:/data/logs
    env_file:
      - ./common.env
      - ./kafka-client.env
    environment:
      - METEOR_SETTINGS=${METEOR_SETTINGS}
    logging:
      driver: "json-file"
      options:
        max-size: "20m"
        max-file: "10"
    depends_on:
      - redis
      - webapp
    networks:
      - sclab-network
  
  ai-service:
    container_name: ai-service
    hostname: ai-service
    image: "873379329511.dkr.ecr.ap-northeast-2.amazonaws.com/sclabio/onpremise-ai-service:latest"
    restart: always
    volumes:
      - ./data/global-bundle.pem:/data/global-bundle.pem
      - ./data/ai-service/logs:/data/logs
    env_file:
      - ./common.env
      - ./ai-service.env
    logging:
      driver: "json-file"
      options:
        max-size: "20m"
        max-file: "10"
    depends_on:
      - redis
      - qdrant
      - webapp
    networks:
      - sclab-network

  sclab-agent:
    container_name: sclab-agent
    hostname: sclab-agent
    image: "sclabio/sclab-agent:latest"
    restart: always
    logging:
      driver: "json-file"
      options:
        max-size: "20m"
        max-file: "10"
    ports:
      - "7890:7890"
    volumes:
      - ./data/db-agent:/data
      - ./jwt:/data/jwt
      - ./cert:/data/cert
    env_file:
      - ./db-agent.env
    networks:
      - sclab-network

  sclab-proxy:
    hostname: sclab-proxy
    image: nginx:alpine3.18
    ports:
      - '80:80'
      - '443:443'
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./cert:/etc/ssl
    restart: always
    depends_on:
      - webapp
    networks:
      - sclab-network
    logging:
      driver: "json-file"
      options:
        max-size: "20m"
        max-file: "10"

networks:
  sclab-network:
    external: true
~~~
- remove mongo block
- remove mongo from depends_on
- add ca file to volume (ex - ./data/global-bundle.pem:/data/global-bundle.pem)

~~~bash
mkdir -p data
cp global-bundle.pem ./data/global-bundle.pem
~~~

### sample MONGO_URL
mongodb://sclab:<insertYourPassword>@docdb-2025-02-27-16-25-01.cluster-c31kwq5bxmah.ap-northeast-2.docdb.amazonaws.com:27017/?tls=true&tlsCAFile=/data/global-bundle.pem&replicaSet=rs0&readPreference=secondaryPreferred&retryWrites=false

