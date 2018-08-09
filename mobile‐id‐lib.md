Android service for signing with Mobile-ID.

#### Example usage of the `MobileSignService`

```java
Context context = null;
String personalCode = null;
String phoneNo = null;
String language = "ENG";
String signingProfile = "LT";
String signatureId = "S0";
List<DataFileDto> dataFiles = null;
String accessTokenPass = null;

BroadcastReceiver receiver = new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
        switch (intent.getStringExtra(MobileSignConstants.MID_BROADCAST_TYPE_KEY)) {
            case MobileSignConstants.SERVICE_FAULT:
                ServiceFault fault = ServiceFault
                        .fromJson(intent.getStringExtra(MobileSignConstants.SERVICE_FAULT));
                // show service fault error message
                break;
            case MobileSignConstants.CREATE_SIGNATURE_CHALLENGE:
                MobileCreateSignatureResponse challenge = MobileCreateSignatureResponse
                        .fromJson(intent.getStringExtra(MobileSignConstants.CREATE_SIGNATURE_CHALLENGE));
                String challengeCode = challenge.getChallengeID();
                // show challenge to the user
                break;
            case MobileSignConstants.CREATE_SIGNATURE_STATUS:
                GetMobileCreateSignatureStatusResponse status =
                        GetMobileCreateSignatureStatusResponse.fromJson(
                                intent.getStringExtra(MobileSignConstants.CREATE_SIGNATURE_STATUS));
                switch (status.getStatus()) {
                    case OUTSTANDING_TRANSACTION:
                        GetMobileCreateSignatureStatusResponse.ProcessStatus processStatus =
                                status.getStatus();
                        // show appropriate status message to the user
                        break;
                    case SIGNATURE:
                        String signature = status.getSignature();
                        // signature received successfully
                        break;
                    default:
                        GetMobileCreateSignatureStatusResponse.ProcessStatus errorStatus =
                                status.getStatus();
                        // show error message to the user
                        break;
                }
                break;
        }
    }
};

// register receiver to get callbacks from the Mobile-ID service
context.registerReceiver(receiver, new IntentFilter(MobileSignConstants.MID_BROADCAST_ACTION));

// prepare the request object
MobileCreateSignatureRequest request = new MobileCreateSignatureRequest();
request.setFormat("BDOC");
request.setVersion("2.1");
request.setMessagingMode("asynchClientServer");
request.setServiceName("DigiDoc3");
request.setAsyncConfiguration(0);
request.setIdCode(personalCode);
request.setPhoneNr(phoneNo);
request.setLanguage(language);
request.setMessageToDisplay("Signing digital document");
request.setSigningProfile(signingProfile);
request.setSignatureId(signatureId);
request.setDatafiles(dataFiles);

// create and start the Mobile-ID service
android.content.Intent intent = new Intent(context, MobileSignService.class);
intent.putExtra(MobileSignConstants.CREATE_SIGNATURE_REQUEST, MobileCreateSignatureRequest.toJson(request));
intent.putExtra(MobileSignConstants.ACCESS_TOKEN_PASS, accessTokenPass);
intent.putExtra(MobileSignConstants.ACCESS_TOKEN_PATH, "/path/to/access/certificates/");
context.startService(intent);

// stop listening for Mobile-ID results, call this in onDestroy for example
context.unregisterReceiver(receiver);
```