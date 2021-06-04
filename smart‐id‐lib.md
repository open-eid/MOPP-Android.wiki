Android service for signing with Smart-ID.

#### Example usage of the `SmartSignService`

```java
public final class SmartIdOnSubscribe implements ObservableOnSubscribe<SmartIdResponse> {

private static final String NOTIFICATION_CHANNEL = "SMART_ID_CHANNEL";
private final Navigator navigator;
private final SignedContainer container;
private final LocalBroadcastManager broadcastManager;
private final String uuid;
private final String personalCode;
private final String country;


public SmartIdOnSubscribe(Navigator navigator, SignedContainer container, String uuid,
                              String personalCode, String country) {
        this.navigator = navigator;
        this.container = container;
        this.broadcastManager = LocalBroadcastManager.getInstance(navigator.activity());
        this.uuid = uuid;
        this.personalCode = personalCode;
        this.country = country;
    }

    @Override
    public void subscribe(ObservableEmitter<SmartIdResponse> emitter) {
        BroadcastReceiver receiver = new BroadcastReceiver() {
            @Override
            public void onReceive(Context context, Intent intent) {
                switch (intent.getStringExtra(SID_BROADCAST_TYPE_KEY)) {
                    case SERVICE_FAULT: {
                        NotificationManagerCompat.from(navigator.activity()).cancelAll();
                        SessionStatusResponse.ProcessStatus status =
                                (SessionStatusResponse.ProcessStatus) intent.getSerializableExtra(SERVICE_FAULT);
                        emitter.onError(SmartIdMessageException
                                .create(navigator.activity(), status));
                        break;
                    }
                    case CREATE_SIGNATURE_DEVICE:
                        emitter.onNext(SmartIdResponse.selectDevice(true));
                        break;
                    case CREATE_SIGNATURE_CHALLENGE:
                        String challenge =
                                intent.getStringExtra(CREATE_SIGNATURE_CHALLENGE);
                        emitter.onNext(SmartIdResponse.challenge(challenge));

                        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
                            NotificationChannel channel = new NotificationChannel(NOTIFICATION_CHANNEL,
                                    NOTIFICATION_CHANNEL + "_NAME", NotificationManager.IMPORTANCE_HIGH);
                            NotificationManager systemService = navigator.activity().getSystemService(NotificationManager.class);
                            if (systemService != null) {
                                systemService.createNotificationChannel(channel);
                            }
                        }
                        NotificationCompat.Builder notification = new NotificationCompat
                                .Builder(navigator.activity(), NOTIFICATION_CHANNEL)
                                .setSmallIcon(R.mipmap.ic_launcher)
                                .setContentText(challenge)
                                .setContentTitle(navigator.activity().getString(R.string.smart_id_challenge))
                                .setPriority(NotificationCompat.PRIORITY_HIGH)
                                .setCategory(NotificationCompat.CATEGORY_SERVICE)
                                .setAutoCancel(true);
                        NotificationManagerCompat.from(navigator.activity())
                                .notify(Integer.parseInt(challenge), notification.build());
                        break;
                    case CREATE_SIGNATURE_STATUS:
                        NotificationManagerCompat.from(navigator.activity()).cancelAll();
                        SmartIDServiceResponse status =
                                SmartIDServiceResponse.fromJson(
                                        intent.getStringExtra(CREATE_SIGNATURE_STATUS));
                        if (status.getStatus() == SessionStatusResponse.ProcessStatus.OK) {
                            emitter.onNext(SmartIdResponse.success(container));
                            emitter.onComplete();
                        } else {
                            emitter.onError(SmartIdMessageException
                                    .create(navigator.activity(), status.getStatus()));
                        }
                        break;
                }
            }
        };

        broadcastManager.registerReceiver(receiver, new IntentFilter(SID_BROADCAST_ACTION));
        emitter.setCancellable(() -> broadcastManager.unregisterReceiver(receiver));

        ConfigurationProvider configurationProvider =
                ((Application) navigator.activity().getApplication()).getConfigurationProvider();
        String displayMessage = navigator.activity()
                .getString(R.string.signature_update_mobile_id_display_message);
        SmartIDSignatureRequest request = SmartCreateSignatureRequestHelper
                .create(container, uuid, configurationProvider.getSidRestUrl(),
                        configurationProvider.getSidSkRestUrl(), country, personalCode, displayMessage);

        android.content.Intent intent = new Intent(navigator.activity(), SmartSignService.class);
        intent.putExtra(CREATE_SIGNATURE_REQUEST, request);
        intent.putStringArrayListExtra(CERTIFICATE_CERT_BUNDLE,
                new ArrayList<>(configurationProvider.getCertBundle()));
        navigator.activity().startService(intent);
    }
}
```

##### Details

```java
// Get configurationProvider
ConfigurationProvider configurationProvider = ((Application) navigator.activity().getApplication()).getConfigurationProvider();
```

```java
// Set display message
String displayMessage = "Sign with app";
```

```java
// Prepare the request object
// Container to be signed, RP UUID, Smart-ID REST url, SID-SK-REST url, user's country, user's personal code and message to display are needed
SmartIDSignatureRequest request = SmartCreateSignatureRequestHelper
                .create(container, uuid, configurationProvider.getSidRestUrl(),
                        configurationProvider.getSidSkRestUrl(), country, personalCode, displayMessage); 
```

```java
// Create and start the Mobile-ID service
android.content.Intent intent = new Intent(navigator.activity(), SmartSignService.class);
intent.putExtra(CREATE_SIGNATURE_REQUEST, request);
intent.putStringArrayListExtra(CERTIFICATE_CERT_BUNDLE, new ArrayList<>(configurationProvider.getCertBundle()));
navigator.activity().startService(intent);
```