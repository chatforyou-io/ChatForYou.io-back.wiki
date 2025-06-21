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
```

# webrtc-config
- WebRtcEndpoint.conf.ini 의 모든 내용을 수정할 필요는 없으며, 간단하게는 아래 두 부분만 수정해도 동작할 수 있습니다.
```yaml
;; TURN server URL.
		;;
		;; When STUN is not enough to open connections through some NAT firewalls,
		;; using TURN is the remaining alternative.
		;;
		;; You don't need to configure both STUN and TURN, because TURN already includes
		;; STUN functionality.
		;;
		;; The provided URL should follow one of these formats:
		;;
		;;   * user:password@ipaddress:port
		;;   * user:password@ipaddress:port?transport=[udp|tcp|tls]
		;;
		;; <ipaddress> MUST be an IP address; domain names are NOT supported.
		;; <transport> is OPTIONAL. Possible values: udp, tcp, tls. Default: udp.
		;;
		;; You need to use a well-working TURN server. Use this to check if it works:
		;; https://webrtc.github.io/samples/src/content/peerconnection/trickle-ice/
		;;
		;; From that check, you should get at least one Server-Reflexive Candidate
		;; (type \"srflx\") AND one Relay Candidate (type \"relay\").
		;;
		turnURL={{turn 서버 주소}}
		
              ----- 중략 -----
		
		;; External IPv4 and IPv6 addresses of the media server.
		;;
		;; Forces all local IPv4 and/or IPv6 ICE candidates to have the given address.
		;; This is really nothing more than a hack, but it's very effective to force a
		;; public IP address when one is known in advance for the media server. In doing
		;; so, KMS will not need a STUN or TURN server, but remote peers will still be
		;; able to contact it.
		;;
		;; You can try using these settings if KMS is deployed on a publicly accessible
		;; server, without NAT, and with a static public IP address. But if it doesn't
		;; work for you, just go back to configuring a STUN or TURN server for ICE.
		;;
		;; Only set this parameter if you know what you're doing, and you understand
		;; 100% WHY you need it. For the majority of cases, you should just prefer to
		;; configure a STUN or TURN server.
		;;
		;; <externalIPv4> is a single IPv4 address.
		;; <externalIPv6> is a single IPv6 address.
		;;
		externalIPv4={{사용 IP}}
```
