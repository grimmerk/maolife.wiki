Welcome to the maolife wiki!

## Purpose

This app is to daily/weekly record pet's (usually cat/dog) breath rate. Monitoring this can avoid some diseases (e.g. cat's HCM, or dog's mitral valve disease) happen or become worse. Higher breath rate is a kind of alert.

## Features

- Support iOS and Android and synchronize everything using realtime Google Firebase Database
- Use Facebook account to login.
- Email Sign up and reset password
- Add/Edit/Remove a pet including some fields, e.g. name and age. 
- Authorize other people to manage the records.
- Add/Remove a Record including some fields, e.g. recordTime, sleep/rest mode (SPR,RRR), per minute breath rate. 
- Directly input a record or use a countdown vibration timer to help
- Statistics: first20Avg (baseline), last20Avg, TotalAvg, 
- Time-series (Line) Chart with tooltips
- show owner list 
- i18n (English and Traditional Chinese)
- tutorial videos to teach how to measure
- export data 
- simple web app to view the charts of exported data from mobile

## Download links
- Web: https://lifeoverflow.github.io/maolife-web
- iOS: https://itunes.apple.com/app/maolife/id1397714182
- Android: https://play.google.com/store/apps/details?id=com.lifeoverflow.maolife 

## Possible feature backlog 

- Show single point if there is only one record (currently it will not show in this case)
- SMS account
- use iOS sharing to export data
- other kinds of measures/records
- [engineer] try https://github.com/invertase/react-native-firebase instead
- [engineer] Use Microsoft's [CodePush](https://github.com/Microsoft/code-push) for update mechanism.
- [engineer] Use https://github.com/i18next/react-i18next instead of the current one
- [engineer] Upgrade Gradle
- "zoom in" of the chart
- another button lets you click one time when you measure 1 breath so that you do not remember how many within 1 min
- Use AI (motion detection) to automatically record breath rate on an embedded device or an available mobile phone
- optional note field for 1 record
- community/social/chat 
- profile picture of a pet
- full web version
- more fields of a pet, e.g. cat or dog, breeds
- show/embed google calendar data for client-veterinarian appointment
- search "sort by owner KID alphabetical order" pet list

## Tutorial videos which teach how to measure respiration rate

- [How to Measure a Resting Respiratory Rate in a Dog](https://www.youtube.com/watch?v=uEptzj6G-Jk)
- [Calgary Veterinarian discusses Resting Respiratory Rate and app](https://www.youtube.com/watch?v=ZwfQh8ldyGM)
- [Counting the Resting Respiratory Rate](https://www.youtube.com/watch?v=f4SBwD4JzFQ)
- [計算犬貓休息時呼吸次數](https://www.youtube.com/watch?v=_TfJhRh-OLA)

## Some Applications to help monitoring Resting Respiratory Rate

- https://itunes.apple.com/tw/app/your-dogs-heart-resting-respiratory-rate/id593676501?l=zh&mt=8
- https://play.google.com/store/apps/details?id=com.happydoublec.cocobreathingrate&hl=en_US 
- https://play.google.com/store/apps/details?id=com.ceva.cardalisv2 & https://itunes.apple.com/tw/app/cardalis/id569166179?platform=iphone&preserveScrollPosition=true#platform/iphone 

## References

- [Sleeping and resting respiratory rates in dogs with subclinical heart disease](https://www.ncbi.nlm.nih.gov/pubmed/24004231)

## Screenshots 

**The below may not be the latest version**, please take a look on https://play.google.com/store/apps/details?id=com.lifeoverflow.maolife

<img src="https://github.com/grimmer0125/grimmer0125.github.io/blob/master/images/kiteretsu/login.png" width="480">

<img src="https://github.com/grimmer0125/grimmer0125.github.io/blob/master/images/kiteretsu/Registration.png" width="480">

<img src="https://github.com/grimmer0125/grimmer0125.github.io/blob/master/images/kiteretsu/petlist.png" width="480">

<img src="https://github.com/grimmer0125/grimmer0125.github.io/blob/master/images/kiteretsu/petdetail.png" width="480">

<img src="https://github.com/grimmer0125/grimmer0125.github.io/blob/master/images/kiteretsu/share.png" width="480">

<img src="https://github.com/grimmer0125/grimmer0125.github.io/blob/master/images/kiteretsu/measure.png" width="480">

<img src="https://github.com/grimmer0125/grimmer0125.github.io/blob/master/images/kiteretsu/measure-2.png" width="480">
