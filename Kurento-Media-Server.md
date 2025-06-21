# 쿠렌토 미디어 서버
- k8s 에 쿠렌토 미디어 서버 배포 방법에 대한 설명입니다. 
- 디플로이먼트 타입의 yaml 로 작성하였습니다.

## 주의사항
- 아래 디플로이먼트에서 webrtc-config 는 kurento-media-server 의 주요 설정파일입니다.
- 반드시 본인 환경에 맞게 수정 후 configmap 으로 만들어 추가하여 넣어주어야 합니다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kurento
  namespace: kurento-media-server
spec:
  replicas: 2
  selector:
    matchLabels:
      app: kurento
  template:
    metadata:
      labels:
        app: kurento
    spec:
      containers:
        - name: kurento
          image: kurento/kurento-media-server
          ports:
            - containerPort: 8888
              protocol: TCP
          volumeMounts:
            - name: config-volume
              mountPath: /etc/kurento/modules/kurento/WebRtcEndpoint.conf.ini
              subPath: WebRtcEndpoint.conf.ini
          imagePullPolicy: Always
      volumes:
        - name: config-volume
          configMap:
            name: webrtc-config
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