# Redis
- k8s 에 Redis 서비스를 배포하기 위한 yaml 파일입니다.
- redis 서비스는 master 1 - slave 2 구조로 구성되어 있습니다.

## Redis Master
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-master
  namespace: redis
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
      role: master
  template:
    metadata:
      labels:
        app: redis
        role: master
    spec:
      securityContext:
        fsGroup: 65534
      containers:
        - name: redis
          image: redis/redis-stack
          command:
            - redis-server
            - '--loadmodule'
            - /usr/lib/redis/modules/redisearch.so
          ports:
            - containerPort: 6379
              protocol: TCP
          securityContext:
            runAsUser: 1000
            allowPrivilegeEscalation: false
          volumeMounts:
            - name: redis-storage
              mountPath: /data
          imagePullPolicy: Always
      volumes:
        - name: redis-storage
          persistentVolumeClaim:
            claimName: redis-pvc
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

## Redis Slave
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-slave
  namespace: redis
spec:
  replicas: 2
  selector:
    matchLabels:
      app: redis
      role: slave
  template:
    metadata:
      labels:
        app: redis
        role: slave
    spec:
      securityContext:
        fsGroup: 65534
      containers:
        - name: redis
          image: redis/redis-stack
          command:
            - redis-server
            - '--slaveof'
            - 'redis-master'
            - '6379'
            - '--loadmodule'
            - /usr/lib/redis/modules/redisearch.so
          ports:
            - containerPort: 6379
              protocol: TCP
          securityContext:
            runAsUser: 1000
            allowPrivilegeEscalation: false
          volumeMounts:
            - name: redis-storage
              mountPath: /data
          imagePullPolicy: Always
      volumes:
        - name: redis-storage
          emptyDir: {}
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