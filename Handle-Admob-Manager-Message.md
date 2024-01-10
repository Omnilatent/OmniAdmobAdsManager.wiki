### HandleAdmobManagerMessage.cs for Admob Manager 1.7.0 - 1.8.0 and Admob SDK 8.x.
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

### HandleAdmobManagerMessage.cs for Admob Manager 1.9.0+ and Admob SDK 8.x.
```
using GoogleMobileAds.Api;
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using Firebase.Analytics;
using Omnilatent.AdMob;
using Omnilatent.FirebaseManagerNS;

//Dependencies: AdmobManager & FirebaseManager
/// <summary>
/// Handle callbacks from Admob version 8.x+
/// </summary>
namespace Omnilatent.AdMob
{
    public class HandleAdmobManagerMessage
    {
        const string fbParamMessage = "message";
        private static AdTrackingEvent interstitialPaidEvent;
        private static AdTrackingEvent rewardAdPaidEvent;
        private static AdTrackingEvent bannerAdPaidEvent;
        private static AdTrackingEvent appOpenAdPaidEvent;

        public static void InitListener(bool success)
        {
            interstitialPaidEvent = new AdTrackingEvent(FirebaseEventName.paid_ad_interstitial);
            rewardAdPaidEvent = new AdTrackingEvent(FirebaseEventName.paid_ad_rewarded);
            bannerAdPaidEvent = new AdTrackingEvent(FirebaseEventName.paid_ad_banner);
            appOpenAdPaidEvent = new AdTrackingEvent(FirebaseEventName.paid_ad_open_ads);

            AdMobManager adMobManager = AdsManager.Instance.GetAdsNetworkHelper(CustomMediation.AD_NETWORK.GoogleAdmob) as AdMobManager;
            adMobManager.onInterstitialLoaded += OnInterstitialLoaded;
            adMobManager.onInterstitialFailedToLoad += OnInterstitialFailedToLoad;
            adMobManager.onInterstitialOpening += OnInterstitialOpening;
            adMobManager.onInterstitialClosed += OnInterstitialClosed;
            adMobManager.onInterstitialFailedToShow += OnInterstitialFailedToShow;
            adMobManager.onInterstitialImpression += OnInterstitialImpression;
            adMobManager.onInterstitialPaidEvent += OnInterstitialPaidEvent;
            adMobManager.onInterstitialRequested += OnInterstitialRequested;
            adMobManager.onInterstitialClicked += (type, ad) => OnAdClicked(type);

            adMobManager.onRewardAdLoaded += OnRewardAdLoaded;
            adMobManager.onRewardAdOpening += OnRewardAdOpening;
            adMobManager.onRewardAdClosed += OnRewardAdClosed;
            adMobManager.onRewardAdFailedToShow += OnRewardAdFailedToShow;
            adMobManager.onRewardAdDidRecordImpression += OnRewardAdImpression;
            adMobManager.onRewardAdFailedToLoad += OnRewardAdFailedToLoad;
            adMobManager.onRewardAdPaidEvent += OnRewardAdPaidEvent;
            adMobManager.onRewardAdUserEarnReward += OnRerwardAdUserEarnReward;
            adMobManager.onRewardAdRequested += OnRewardAdRequested;
            adMobManager.onRewardUserClick += (type, ad) => OnAdClicked(type);

            adMobManager.onAOAdFailedToLoad += OnAppOpenAdFailedToLoad;
            adMobManager.onAOAdLoaded += OnAppOpenAdLoaded;
            adMobManager.onAOAdPaidEvent += OnAppOpenAdPaidEvent;
            adMobManager.onAOAdFailedToPresentFullScreenContent += OnAppOpenAdFailedToShow;
            adMobManager.onAOAdDidPresentFullScreenContent += OnAppOpenAdOpening;
            adMobManager.onAOAdDidDismissFullScreenContent += OnAppOpenAdClosed;
            adMobManager.onAOAdDidRecordImpression += OnAppOpenAdImpression;
            adMobManager.onAOAdRequested += OnAppOpenAdRequested;
            adMobManager.onAOAdUserClickEvent += (type, ad) => OnAdClicked(type);

            adMobManager.onBannerFailedToLoad += OnBannerFailedToLoad;
            adMobManager.onBannerPaidEvent += OnBannerPaidEvent;
            adMobManager.onBannerLoaded += OnBannerLoaded;
            adMobManager.onBannerRequested += OnBannerRequested;
            adMobManager.onBannerUserClick += (type, view) => OnAdClicked(type);
        }

        static void LogAdResponse(AdPlacement.Type adPlacementType, ResponseInfo info, AdValue adValue, AdTrackingEvent adTrackingEvent)
        {
            FirebaseManager.LogEvent(adTrackingEvent.EventName,
                new Parameter(FirebaseEventParamater.placement_id, adPlacementType.ToString()),
                new Parameter(FirebaseEventParamater.ad_unit_id, CustomMediation.GetAdmobID(adPlacementType)),
                new Parameter(FirebaseEventParamater.precision_type, adValue.Precision.ToString()),
                new Parameter(FirebaseEventParamater.revenue_micro, adValue.Value),
                new Parameter(FirebaseEventParamater.ad_source_id, info.GetLoadedAdapterResponseInfo().AdSourceId),
                new Parameter(FirebaseEventParamater.ad_source_name, info.GetLoadedAdapterResponseInfo().AdSourceName),
                new Parameter(FirebaseEventParamater.loading_time, adTrackingEvent.TimeData.GetTime())
            );
        }

        public static string CheckMessageTooLong(string msg)
        {
            if (msg.Length > 100)
            {
                Debug.Log("Message longer than 100 characters, message will be trimmed.");
                msg = msg.Substring(0, 99);
            }

            return msg;
        }

        #region General

        private static void OnAdLoaded(AdPlacement.Type adPlacementType) { FirebaseManager.LogEvent($"AdmobLoaded_{adPlacementType}"); }

        private static void OnAdOpened(AdPlacement.Type adPlacementType)
        {
            #if UNITY_EDITOR
            Time.timeScale = 1f;
            #endif
            FirebaseManager.LogEvent($"AdmobOpen_{adPlacementType}");
        }

        private static void OnAdFailedToShow(AdPlacement.Type adPlacementType, AdError adError)
        {
            string errorMsg = CheckMessageTooLong(adError.GetMessage());
            // FirebaseManager.LogEvent($"AdmobFailShow_{adPlacementType}", fbParamMessage, errorMsg);
            LogAdError(adPlacementType, FirebaseEventName.ad_error_show, errorMsg);
        }

        private static void OnAdFailedToLoad(AdPlacement.Type adPlacementType, AdError adError)
        {
            string errorMsg = CheckMessageTooLong(adError.GetMessage());
            // FirebaseManager.LogEvent($"AdmobFailLoad_{adPlacementType}", fbParamMessage, errorMsg);
            LogAdError(adPlacementType, FirebaseEventName.ad_error_load, errorMsg);
        }

        static void LogAdError(AdPlacement.Type adPlacementType, string eventName, string errorMsg)
        {
            FirebaseManager.LogEvent(eventName,
                new Parameter(FirebaseEventParamater.ad_unit_id, CustomMediation.GetAdmobID(adPlacementType)),
                new Parameter(FirebaseEventParamater.placement_id, adPlacementType.ToString()),
                new Parameter(FirebaseEventParamater.error_reason, errorMsg)
            );
        }

        private static void OnAdClosed(AdPlacement.Type adPlacementType)
        {
            FirebaseManager.LogEvent($"AdmobClosed_{adPlacementType}");
            // HandleAdsManagerMessage.ShowGameBanner();
        }

        private static void OnAdImpression(AdPlacement.Type adPlacementType)
        {
            FirebaseManager.LogEvent($"AdmobImpression_{adPlacementType}");
        }

        private static void OnAdPaidEvent(AdPlacement.Type adPlacementType, AdValue adValue)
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

            #if OMNILATENT_APPSFLYER_WRAPPER
            Dictionary<string, string> additionalData = new Dictionary<string, string>()
            {
                { "ad_unit_id ", CustomMediation.GetAdmobID(adPlacementType) },
            };
            Omnilatent.AppsFlyerWrapperNS.AppsFlyerWrapper.TrackRevenueAdmob(adValue.Value, adValue.CurrencyCode, "show_ad",
                additionalData);
            #endif
        }

        private static void OnAdClicked(AdPlacement.Type type)
        {
            FirebaseManager.LogEvent(FirebaseEventName.ad_click_custom,
                new Parameter(FirebaseEventParamater.ad_unit_id, CustomMediation.GetAdmobID(type)),
                new Parameter(FirebaseEventParamater.placement_id, type.ToString())
            );
        }

        #endregion

        #region Interstitial

        private static void OnInterstitialRequested(AdPlacement.Type adPlacementType)
        {
            //.Log($"Interstitial requested {adPlacementType}");
            interstitialPaidEvent.TimeData.Restart();
        }

        private static void OnInterstitialLoaded(AdPlacement.Type adPlacementType, InterstitialAd ad)
        {
            OnAdLoaded(adPlacementType);
            interstitialPaidEvent.TimeData.Stop();
            //.Log($"Interstitial loaded {adPlacementType}. Load time: {interstitialPaidEvent.TimeData.GetTime()}");
        }

        private static void OnInterstitialFailedToLoad(AdPlacement.Type adPlacementType, InterstitialAd ad, AdError adError)
        {
            OnAdFailedToLoad(adPlacementType, adError);
            interstitialPaidEvent.TimeData.Stop();
        }

        private static void OnInterstitialPaidEvent(AdPlacement.Type adPlacementType, InterstitialAd ad, AdValue adValue)
        {
            OnAdPaidEvent(adPlacementType, adValue);
            LogAdResponse(adPlacementType, ad.GetResponseInfo(), adValue, interstitialPaidEvent);
        }

        private static void OnInterstitialFailedToShow(AdPlacement.Type adPlacementType, InterstitialAd ad, AdError adError)
        {
            OnAdFailedToShow(adPlacementType, adError);
        }

        private static void OnInterstitialOpening(AdPlacement.Type adPlacementType, InterstitialAd ad)
        {
            OnAdOpened(adPlacementType);
        }

        private static void OnInterstitialClosed(AdPlacement.Type adPlacementType, InterstitialAd ad)
        {
            OnAdClosed(adPlacementType);
        }

        private static void OnInterstitialImpression(AdPlacement.Type adPlacementType, InterstitialAd ad)
        {
            OnAdImpression(adPlacementType);
        }

        #endregion

        #region Rewarded Ad

        private static void OnRewardAdRequested(AdPlacement.Type adPlacementType)
        {
            rewardAdPaidEvent.TimeData.Restart();
        }

        private static void OnRewardAdFailedToLoad(AdPlacement.Type adPlacementType, RewardedAd rewardAd, LoadAdError adError)
        {
            OnAdFailedToLoad(adPlacementType, adError);
            rewardAdPaidEvent.TimeData.Stop();
        }

        private static void OnRewardAdLoaded(AdPlacement.Type adPlacementType, RewardedAd ad)
        {
            OnAdLoaded(adPlacementType);
            rewardAdPaidEvent.TimeData.Stop();
        }

        private static void OnRewardAdPaidEvent(AdPlacement.Type adPlacementType, RewardedAd rewardAd, AdValue adError)
        {
            LogAdResponse(adPlacementType, rewardAd.GetResponseInfo(), adError, rewardAdPaidEvent);
            rewardAdPaidEvent.TimeData.Stop();
        }

        private static void OnRerwardAdUserEarnReward(AdPlacement.Type placementType, RewardedAd rewardedAd, Reward reward)
        {
            FirebaseManager.LogEvent($"AdmobUserEarnReward_{placementType}");
            FirebaseManager.LogEvent(FirebaseEventName.ad_reward_completion,
                new Parameter(FirebaseEventParamater.ad_unit_id, CustomMediation.GetAdmobID(placementType)),
                new Parameter(FirebaseEventParamater.placement_id, placementType.ToString())
            );
        }

        private static void OnRewardAdFailedToShow(AdPlacement.Type adPlacementType, RewardedAd rewardAd, AdError adError)
        {
            OnAdFailedToShow(adPlacementType, adError);
        }

        private static void OnRewardAdOpening(AdPlacement.Type adPlacement, RewardedAd ad)
        {
            OnAdOpened(adPlacement);
        }

        private static void OnRewardAdClosed(AdPlacement.Type adPlacement, RewardedAd ad)
        {
            OnAdClosed(adPlacement);
        }

        private static void OnRewardAdImpression(AdPlacement.Type adPlacement, RewardedAd ad)
        {
            OnAdOpened(adPlacement);
        }

        #endregion

        #region App Open Ad

        private static void OnAppOpenAdRequested(AdPlacement.Type adPlacementType)
        {
            appOpenAdPaidEvent.TimeData.Restart();
        }

        private static void OnAppOpenAdFailedToLoad(AdPlacement.Type adPlacementType, AppOpenAd ad, AdError adError)
        {
            OnAdFailedToLoad(adPlacementType, adError);
            appOpenAdPaidEvent.TimeData.Stop();
        }

        private static void OnAppOpenAdLoaded(AdPlacement.Type adPlacementType, AppOpenAd ad)
        {
            OnAdLoaded(adPlacementType);
            appOpenAdPaidEvent.TimeData.Stop();
        }

        private static void OnAppOpenAdPaidEvent(AdPlacement.Type adPlacementType, AppOpenAd ad, AdValue adValue)
        {
            OnAdPaidEvent(adPlacementType, adValue);
            LogAdResponse(adPlacementType, ad.GetResponseInfo(), adValue, appOpenAdPaidEvent);
        }

        private static void OnAppOpenAdFailedToShow(AdPlacement.Type adPlacementType, AppOpenAd ad, AdError adError)
        {
            OnAdFailedToShow(adPlacementType, adError);
        }

        private static void OnAppOpenAdOpening(AdPlacement.Type adPlacementType, AppOpenAd ad)
        {
            OnAdOpened(adPlacementType);
        }

        private static void OnAppOpenAdClosed(AdPlacement.Type adPlacementType, AppOpenAd ad)
        {
            OnAdClosed(adPlacementType);
        }

        private static void OnAppOpenAdImpression(AdPlacement.Type adPlacementType, AppOpenAd ad)
        {
            OnAdImpression(adPlacementType);
        }

        #endregion

        #region Banner

        private static void OnBannerRequested(AdPlacement.Type adPlacementType)
        {
            bannerAdPaidEvent.TimeData.Restart();
        }

        private static void OnBannerLoaded(AdPlacement.Type adPlacementType, BannerView ad)
        {
            OnAdLoaded(adPlacementType);
            bannerAdPaidEvent.TimeData.Stop();
        }

        private static void OnBannerFailedToLoad(AdPlacement.Type adPlacementType, BannerView ad, AdError adError)
        {
            OnAdFailedToLoad(adPlacementType, adError);
            bannerAdPaidEvent.TimeData.Stop();
        }

        private static void OnBannerPaidEvent(AdPlacement.Type adPlacementType, BannerView ad, AdValue adValue)
        {
            OnAdPaidEvent(adPlacementType, adValue);
            LogAdResponse(adPlacementType, ad.GetResponseInfo(), adValue, bannerAdPaidEvent);
            bannerAdPaidEvent.TimeData.Reset();
        }

        #endregion
    }

    public partial class FirebaseEventName
    {
        public const string ad_click_custom = "ad_click_custom";
        public const string ad_reward_completion = "ad_reward_completion";
        public const string ad_error_load = "ad_error_load";
        public const string ad_error_show = "ad_error_show";
        public const string paid_ad_interstitial = "paid_ad_interstitial";
        public const string paid_ad_rewarded = "paid_ad_rewarded";
        public const string paid_ad_banner = "paid_ad_banner";
        public const string paid_ad_open_ads = "paid_ad_open_ads";
    }

    public partial class FirebaseEventParamater
    {
        public const string ad_unit_id = "ad_unit_id";
        public const string placement_id = "placement_id";
        public const string error_reason = "error_reason";
        public const string precision_type = "precision_type";
        public const string revenue_micro = "revenue_micro";
        public const string ad_source_id = "ad_source_id";
        public const string ad_source_name = "ad_source_name";
        public const string loading_time = "loading_time";
    }
}
```

### Tracking Event Class:

```
using System.Diagnostics;
using Firebase.Analytics;
using Debug = UnityEngine.Debug;

namespace Omnilatent.FirebaseManagerNS
{
    public class TrackingEventBase
    {
        public string EventName;

        public TrackingEventBase(string eventName)
        {
            EventName = eventName;
        }
    }

    public class AdTrackingEvent : TrackingEventBase
    {
        public EventTimeData TimeData;

        public AdTrackingEvent(string eventName) : base(eventName)
        {
            TimeData = new EventTimeData();
        }
    }

    public class EventTimeData
    {
        private Stopwatch _stopwatch;
        public Stopwatch Stopwatch { get => _stopwatch; }

        /// <summary>
        /// Don't log event if time (ms) is less than this amount
        /// </summary>
        public static long MINIMUM_TRACKED_TIME_MS = 1000;

        public EventTimeData()
        {
            _stopwatch = new Stopwatch();
        }

        public void Start()
        {
            _stopwatch.Start();
        }

        public void Stop()
        {
            _stopwatch.Stop();
        }

        /// <summary>
        /// Return elapsed time in milisecond
        /// </summary>
        public long GetTime()
        {
            return _stopwatch.ElapsedMilliseconds;
        }

        public void Restart()
        {
            _stopwatch.Restart();
        }

        public void Reset()
        {
            _stopwatch.Reset();
        }
    }
}
```