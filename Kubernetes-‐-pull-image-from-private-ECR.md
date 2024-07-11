## create secret
~~~bash
kubectl create secret docker-registry sclab-ecr-sec \
  --docker-server=873379329511.dkr.ecr.ap-northeast-2.amazonaws.com \
  --docker-username=AWS \
  --docker-password=$(aws ecr get-login-password --region ap-northeast-2) \
  --docker-email=<your_email>
~~~

## check secret
~~~bash
kubectl get secret
~~~

## use secret
~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sclab-webapp-deployment
  namespace: default
spec:
  replicas: 2
  selector:
    matchLabels:
      app: sclab-webapp
  template:
    metadata:
      labels:
        app: sclab-webapp
    spec:
      containers:
      - name: sclab-webapp
        image: 873379329511.dkr.ecr.ap-northeast-2.amazonaws.com/sclabio/onpremise-webapp:latest
        imagePullPolicy: Always
        ports:
          - containerPort: 80
        resources:
          requests:
            cpu: 250m
          limits:
            cpu: 1000m
        env:
          - ROOT_URL=https://your-domain.com
          - HTTP_FORWARDED_COUNT=1
          - LOG_LEVEL=info
          - MONGO_URL=mongodb://mongo-host:27017/sclab
          - PORT=80
          - NODE_ENV=production
          - MONGO_DB_READ_PREFERENCE=primaryPreferred
          - MONGO_DB_POOL_SIZE=20
          - METEORD_NODE_OPTIONS=--max-old-space-size=4096
          - MAIL_URL=smtp://mail:25
          - NODE_TLS_REJECT_UNAUTHORIZED=0
          - QDRANT_CLUSTER_URL="http://qdrant:6333"
          - QDRANT_API_KEY=""
          - OPENAI_KEY=""
          - SERVER_ID=1
          - ADD_INDEX=1
          - API_JWT_KEY=
          - API_JWT_PUB_KEY=
          - IOT_JWT_KEY=
          - IOT_JWT_PUB_KEY=
          - SERVER_FILE_URL=https://your-domain.com
          - name: "METEOR_SETTINGS"
            valueFrom:
              configMapKeyRef:
                name: webapp-meteor-setting
                key: settings.json
      imagePullSecrets:
      - name: sclab-ecr-sec

---
apiVersion: v1
kind: ConfigMap
metadata:
  name: webapp-meteor-setting
  namespace: default
data:
  settings.json: |
    {
      "public": {
        "siteName": "SCLAB",
        "siteDescription": "SCLAB",
        "defaultLanguage": "ko",
        "analyticsSettings": {
          "Google Analytics" : {"trackingId": ""}
        },
        "storagePath": "/data/files",
        "pageSize": 12,
        "noImg": "/static/img/no_img.png",
        "themeDefaultImg": "/static/img/theme_default.png",
        "staticFilePath": "/static",
        "supportName": "Support Team",
        "supportEmail": "support@sclab.io",
        "siteDomain": "sclab.io",
        "mainPrefix": "",
        "sso": [],
        "useForceSSL": false,
        "uploadMaxMB": 15,
        "editorHosts": ["localhost", "127.0.0.1"],
        "ai": {
          "chat": {
            "prompt": "Use the following pieces of context to answer the question at the end. If you do not know the answer, just say that you do not know, do not try to make up an answer.",
            "resPrompt": "Within the fused documents, as much as possible, That is a very detailed, helpful answer."
          }
        }
      },
      "private": {
        "adminEmail": "admin@sclab.io",
        "adminPassword": "admin",
        "license": "LICENSE CODE HERE"
      },
      "redisOplog": {
        "redis": {
          "port": 6379,
          "host": "redis"
        },
        "retryIntervalMs": 10000,
        "mutationDefaults": {
          "optimistic": false,
          "pushToRedis": true
        },
        "debug": false
      }
    }
~~~