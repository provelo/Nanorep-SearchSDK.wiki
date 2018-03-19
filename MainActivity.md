
Initializing the Nanorep instance
```
package pablorovelo.com.search_example;

import android.content.Context;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;

import com.nanorep.nanoclient.AccountParams;
import com.nanorep.nanoclient.Interfaces.NRExtraDataListener;
import com.nanorep.nanoclient.Nanorep;

import java.util.ArrayList;

import nanorep.nanowidget.Components.AbstractViews.NRCustomLikeView;
import nanorep.nanowidget.Fragments.NRMainFragment;
import nanorep.nanowidget.SearchInjector;
import nanorep.nanowidget.SearchViewsProvider;

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        initNanorep();
    }

    SearchViewsProvider myViewsProvider = new SearchViewsProvider(){
        @Override
        public int getCustomLikeviewLayout() {
            return R.layout.custom_like_view;
        }

        @Override
        public NRCustomLikeView getLikeView(Context context) {
            return new myCustomLikeView(context, this);
        }
    };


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

    public void openMainFragment() {
        getSupportFragmentManager()
                .beginTransaction()
                .replace(R.id.content_main, NRMainFragment.newInstance(new SearchInjector() {
                    @Override
                    public SearchViewsProvider getUiProvider() {
                        return myViewsProvider;  //PS WORK
                    }
                }))
                .commitAllowingStateLoss();
    }

}
```