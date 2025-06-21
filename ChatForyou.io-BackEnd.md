# ChatForYou.io BackEnd
- chatforyou.io 백엔드에 관한 배포 yaml 입니다.
- 자세한 개발 정보는 아래 내용을 참고해주시기 바랍니다.
https://github.com/chatforyou-io/ChatForYou.io-back

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chatforyou-io
  namespace: chatforyou-io
spec:
  replicas: 1
  selector:
    matchLabels:
      app: chatforyou-io
  template:
    metadata:
      labels:
        app: chatforyou-io
    spec:
      imagePullSecrets:
        - name: github-token-bakend
      containers:
        - name: chatforyou-container
          image: {{배포할 이미지 명}}
          ports:
            - containerPort: 8443
              protocol: TCP
          env:
            - name: REDIS_URL
              value: redis-master-headless.redis.svc.cluster.local
            - name: REDIS_MASTER_PORT
              value: '6379'
            - name: REDIS_SLAVE_PORT
              value: '6379'
          volumeMounts:
            - name: config-volume
              mountPath: /config/application.properties
              subPath: application.properties
          imagePullPolicy: IfNotPresent
      volumes:
        - name: config-volume
          configMap:
            name: chatforyou-spring-config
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