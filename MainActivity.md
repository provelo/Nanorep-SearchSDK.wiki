
Initializing the Nanorep instance
```
/**
     * Initializing Nanorep
     */
    private void initNanorep() {
        AccountParams accountParams = new AccountParams("gojek", "English");
        accountParams.setLabelsMode(true);
        //First we initialize the Nanorep instance
        Nanorep.initialize(accountParams);
        //Nanorep.getInstance().setHttpRequestTimeout(15);  //If needed to override
        Nanorep.getInstance().setWidgetListener(new Nanorep.NanoRepWidgetListener() {

            /**
             * Before sending the information
             * @param channelDescription
             * @param extraData
             * @param listener
             */
            @Override
            public void personalInfoWithExtraData(String channelDescription, String extraData, NRExtraDataListener listener) {

            }

            /**
             * After submitting the form
             * @param formData - Forms inside the sdk, have the capability to upload files.
             * @param fileUploadPaths -
             */
            @Override
            public void onSubmitSupportForm(String formData, ArrayList<String> fileUploadPaths) {
               // log.i( tag:"formData", formData);
               // lof.i( tab:"fileUpload", fileUploadPaths);

            }

            /**
             * After we get the configuration, then we execute this method
             */
            @Override
            public void onConfigurationFetched() {
                openMainFragment();
            }

            /**
             * When the app needs to handle images, for example when caching an image
             */
            @Override
            public void onCachedImageRequest(String url, Nanorep.NRCachedImageResponder responder) {

            }

            /**
             *
             */
            @Override
            public void onInitializationFailure() {

            }

            /**
             *
             */
            @Override
            public void onEmptyDataResponse() {

            }
        });
    }
```