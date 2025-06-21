# Coturn
- k8s 에 coturn 서버 방법에 대한 설명입니다.
- 스테이트풀 셋 타입의 yaml 로 작성하였습니다.
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: coturn
  namespace: coturn
spec:
  replicas: 1
  serviceName: coturn
  selector:
    matchLabels:
      app: coturn
  template:
    metadata:
      labels:
        app: coturn
    spec:
      containers:
        - name: coturn
          image: coturn/coturn:latest
          ports:
            - containerPort: 3478
              protocol: TCP
            - containerPort: 3478
              protocol: UDP
          volumeMounts:
            - name: config
              mountPath: /etc/turnserver.conf
              subPath: turnserver.conf
            - name: logs
              mountPath: /var/log/turnserver
          imagePullPolicy: Always
      volumes:
        - name: config
          configMap:
            name: coturn-config
        - name: logs
          emptyDir: {}
      restartPolicy: Always
      terminationGracePeriodSeconds: 30
      dnsPolicy: ClusterFirst
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      partition: 0
  revisionHistoryLimit: 10
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Retain
    whenScaled: Retain
```