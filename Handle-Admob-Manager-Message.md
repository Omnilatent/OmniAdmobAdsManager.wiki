HandleAdmobManagerMessage.cs for Admob Manager 1.7.0 - 1.8.0 and Admob SDK 8.x.
```
using GoogleMobileAds.Api;
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using Firebase.Analytics;
using Omnilatent.AdMob;

//Dependencies: AdmobManager & FirebaseManager
/// <summary>
/// Handle callbacks from Admob version 8.x+
/// </summary>
namespace Omnilatent.AdMob
{
#if ADMOB_8
    public class HandleAdmobManagerMessage
    {
        const string fbParamMessage = "message";

        public static void InitListener(bool success)
        {
            AdMobManager adMobManager = AdsManager.Instance.GetAdsNetworkHelper(CustomMediation.AD_NETWORK.GoogleAdmob) as AdMobManager;
            adMobManager.onInterstitialLoaded += OnInterstitialLoaded;
            adMobManager.onInterstitialFailedToLoad += OnInterstitialFailedToLoad;
            adMobManager.onInterstitialOpening += OnInterstitialOpening;
            adMobManager.onInterstitialClosed += OnInterstitialClosed;
            adMobManager.onInterstitialFailedToShow += OnInterstitialFailedToShow;
            adMobManager.onInterstitialImpression += OnInterstitialImpression;
            adMobManager.onInterstitialPaidEvent += OnInterstitialPaidEvent;

            adMobManager.onRewardAdLoaded += OnInterstitialLoaded;
            adMobManager.onRewardAdOpening += OnInterstitialOpening;
            adMobManager.onRewardAdClosed += OnInterstitialClosed;
            adMobManager.onRewardAdFailedToShow += OnInterstitialFailedToShow;
            adMobManager.onRewardAdDidRecordImpression += OnInterstitialImpression;
            adMobManager.onRewardAdFailedToLoad += OnInterstitialFailedToLoad;
            adMobManager.onRewardAdPaidEvent += OnInterstitialPaidEvent;
            adMobManager.onRewardAdUserEarnReward += OnRerwardAdUserEarnReward;

            adMobManager.onAOAdPaidEvent += OnInterstitialPaidEvent;
            adMobManager.onAOAdFailedToPresentFullScreenContent += OnInterstitialFailedToShow;
            adMobManager.onAOAdDidPresentFullScreenContent += OnInterstitialOpening;
            adMobManager.onAOAdDidDismissFullScreenContent += OnInterstitialClosed;
            adMobManager.onAOAdDidRecordImpression += OnInterstitialImpression;

            adMobManager.onBannerFailedToLoad += OnInterstitialFailedToLoad;
            adMobManager.onBannerPaidEvent += OnInterstitialPaidEvent;
        }

        #region Handle Admob callbacks

        private static void OnInterstitialLoaded(AdPlacement.Type adPlacementType)
        {
            FirebaseManager.LogEvent($"AdmobLoaded_{adPlacementType}");
        }

        private static void OnInterstitialFailedToLoad(AdPlacement.Type adPlacementType, AdError adError)
        {
            FirebaseManager.LogEvent($"AdmobFailLoad_{adPlacementType}", fbParamMessage, adError.GetMessage());
        }

        private static void OnInterstitialOpening(AdPlacement.Type adPlacementType)
        {
            FirebaseManager.LogEvent($"AdmobOpen_{adPlacementType}");
        }

        private static void OnInterstitialClosed(AdPlacement.Type adPlacementType)
        {
            FirebaseManager.LogEvent($"AdmobClosed_{adPlacementType}");
        }

        private static void OnInterstitialFailedToShow(AdPlacement.Type adPlacementType, AdError adError)
        {
            FirebaseManager.LogEvent($"AdmobFailShow_{adPlacementType}", fbParamMessage, adError.GetMessage());
        }

        private static void OnInterstitialImpression(AdPlacement.Type adPlacementType)
        {
            FirebaseManager.LogEvent($"AdmobImpression_{adPlacementType}");
        }

        private static void OnInterstitialPaidEvent(AdPlacement.Type adPlacementType, AdValue adValue)
        {
            Parameter[] fbParams = new Parameter[]
            {
                new Parameter("currency_code", adValue.CurrencyCode),
                new Parameter("precision", adValue.Precision.ToString()),
                new Parameter("value", (double)adValue.Value),
            };
            FirebaseManager.LogEvent($"AdmobPaid_{adPlacementType}", fbParams);
#if ADJUST_UNITY
        Omnilatent.AdjustUnity.AdjustWrapper.TrackRevenueAdmob(adValue.AdValue.Value, adValue.AdValue.CurrencyCode);
#endif
        }

        private static void OnRerwardAdUserEarnReward(AdPlacement.Type placementType, Reward arg2)
        {
            FirebaseManager.LogEvent($"AdmobUserEarnReward_{placementType}");
        }

        #endregion
    }
#endif
}
```

HandleAdmobManagerMessage.cs for Admob Manager 1.9.0+ and Admob SDK 8.x.
```

```