# ChatForyou.io FrontEnd. 
- chatforyou.io front 에 관한 배포 yaml 입니다.  
- 자세한 개발 정보는 아래 내용을 참고해주시기 바랍니다.  
GitHub Repo : https://github.com/chatforyou-io/front-chatforyou-io

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chatforyou-nextjs-app
  namespace: chatforyou-io
spec:
  replicas: 1
  selector:
    matchLabels:
      app: chatforyou-nextjs-app
  template:
    metadata:
      labels:
        app: chatforyou-nextjs-app
    spec:
      imagePullSecrets:
        - name: github-token-frontend
      containers:
        - name: nextjs-container
          image: {{이미지명}}
          ports:
            - containerPort: 3000
              protocol: TCP
          volumeMounts:
            - name: config-volume
              mountPath: /.env
              subPath: .env
          imagePullPolicy: IfNotPresent
      volumes:
        - name: config-volume
          configMap:
            name: chatforyou-nextjs-config
      restartPolicy: Always
      terminationGracePeriodSeconds: 30
      dnsPolicy: ClusterFirst
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 25%
      maxSurge: 25%
  revisionHistoryLimit: 10
  progressDeadlineSeconds: 600
```
