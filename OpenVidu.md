# 오픈비두 서비스
- k8s 에 오픈비두 서비스 배포 방법에 대한 설명입니다.
- 디플로이먼트 타입의 yaml 로 작성하였습니다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: openvidu-media-server
  namespace: openvidu
spec:
  replicas: 2
  selector:
    matchLabels:
      app: openvidu-media-server
  template:
    metadata:
      labels:
        app: openvidu-media-server
    spec:
      containers:
        - name: openvidu-media-server
          image: openvidu/openvidu-server:2.30.0
          ports:
            - containerPort: 4443
              protocol: TCP
          envFrom:
            - configMapRef:
                name: openvidu-config
          volumeMounts:
            - name: docker-sock
              mountPath: /var/run/docker.sock
          imagePullPolicy: Always
      volumes:
        - name: docker-sock
          hostPath:
            path: /var/run/docker.sock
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


# openvidu-config
- openvidu-config 에 대한 파일입니다.
- 아래 파일에 해당하는 모든 옵션을 사용해야하는 것은 아니나 필수 옵션을 꼭! 사용해야합니다.
```json
{
	"CERTIFICATE_TYPE": "letsencrypt", --> 필수
	"COTURN_IP": "{{turn 서버 주소}}", --> 필수
	"COTURN_PORT": "{{turn 서버 포트}}", --> 필수
	"DOMAIN_OR_PUBLIC_IP": "{{도메인 or 퍼블릭 ip}}", --> 필수
	"HTTPS_PORT": "4443", --> 필수
	"HTTP_PORT": "80", --> 필수
	"KMS_URIS": "[\"{{kurento 서버 주소}}"]", --> 필수
	"OPENVIDU_CDR": "true",
	"OPENVIDU_CDR_PATH": "/opt/openvidu/cdr",
	"OPENVIDU_RECORDING": "true",
	"OPENVIDU_RECORDING_AUTOSTOP_TIMEOUT": "120",
	"OPENVIDU_RECORDING_COMPOSED_URL": "",
	"OPENVIDU_RECORDING_CUSTOM_LAYOUT": "/opt/openvidu/custom-layout",
	"OPENVIDU_RECORDING_DEBUG": "false",
	"OPENVIDU_RECORDING_NOTIFICATION": "publisher_moderator",
	"OPENVIDU_RECORDING_PATH": "/opt/openvidu/recordings",
	"OPENVIDU_RECORDING_PUBLIC_ACCESS": "false",
	"OPENVIDU_SECRET": "chatforyousystem",
	"OPENVIDU_SESSIONS_GARBAGE_INTERVAL": "0",
	"OPENVIDU_SESSIONS_GARBAGE_THRESHOLD": "3600",
	"OPENVIDU_STREAMS_ALLOW_TRANSCODING": "FALSE",
	"OPENVIDU_STREAMS_FORCED_VIDEO_CODEC": "MEDIA_SERVER_PREFERRED",
	"OPENVIDU_STREAMS_VIDEO_MAX_RECV_BANDWIDTH": "1000",
	"OPENVIDU_STREAMS_VIDEO_MAX_SEND_BANDWIDTH": "1000",
	"OPENVIDU_STREAMS_VIDEO_MIN_RECV_BANDWIDTH": "300",
	"OPENVIDU_STREAMS_VIDEO_MIN_SEND_BANDWIDTH": "300",
	"OPENVIDU_WEBHOOK": "true",
	"OPENVIDU_WEBHOOK_ENDPOINT": "{{webhook URL}}",
	"OPENVIDU_WEBHOOK_EVENTS": "[\"sessionCreated\",\"sessionDestroyed\",\"participantJoined\",\"participantLeft\",\"webrtcConnectionCreated\",\"webrtcConnectionDestroyed\",\"recordingStatusChanged\",\"filterEventDispatched\",\"signalSent\",\"mediaNodeStatusChanged\",\"autoscaling\",\"nodeCrashed\",\"nodeRecovered\"]",
	"OPENVIDU_WEBHOOK_HEADERS": "[]",
	"OPENVIDU_WEBRTC_ICE_SERVERS": "[\"url={{turn 서버 주소}}"]" --> 필수
}
```