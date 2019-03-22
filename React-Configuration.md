# Configuring the frontend

The frontend has three different ways to be customized:
1. [CSS Styling](#css)
2. [Images and sounds](#images)
3. [SIP configuration](#sip)

# <a name="css"/>CSS Styling

All of the colors, borders, padding, layout, etc. of the website is customized through CSS styles. The themes and colors of the website can easily be changed by just manipulating the CSS of the page. The [CSS file](https://github.com/QuinnBast/SaskTel-Communication-Portal/blob/master/frontend/css/main.css) can be modified as needed and is loaded into the page in the [App.js file](https://github.com/QuinnBast/SaskTel-Communication-Portal/blob/master/frontend/js/App.jsx): `import "../dist/main.css";`. This line ensures the CSS file is loaded into the bundle when it is created, allowing it to be included in the website.

# <a name="images"/>Images and sounds

Images and sounds can be included into the webpack bundle by adding them into the `assets` directory. When an object is added to the assets directory, it must be loaded into the bundle with url-loader. For example,  assume a file "test.jpg" exists in the `assets` folder. It must be imported into the javascript with `import testimage from "../../assets/test.jpg`. This will ensure that the image is loaded into the javascript bundle as the file path is loaded through url-loader when the bundle is created. <br/>

### Configuring url-loader for different file types

Currently, url-loader is only configured to recognize the folowing file extensions: <br/>
.bmp, .gif, .jpg, .jpeg, .png, .ogg <br/><br/>
In order to allow different file types to be loaded into the bundle, [configure webpack](https://github.com/QuinnBast/SaskTel-Communication-Portal/blob/RTCNewUi/frontend/webpack.config.js)'s file loader module to allow for additional file types. The configuration for url-loader is as follows
```
            {
                test: [/\.bmp$/, /\.gif$/, /\.jpe?g$/, /\.png$/, /\.ogg$/],
                loader: require.resolve("url-loader"),
                options: {
                    limit: 10000,
                    name: "../dist/images/[name].[ext]",
                },
            },
```

By adding more file extensions to the `test: [/\.bmp$/, /\.gif$/, /\.jpe?g$/, /\.png$/, /\.ogg$/],` line of the url-loader module configuration, additional file types can be matched. The matching is done through a regular expression.


### Changing sounds

Sounds that are produced on the website are generated from the [AudioController](https://github.com/QuinnBast/SaskTel-Communication-Portal/blob/RTCNewUi/frontend/js/comps/AudioController.jsx) file. This file allows audio to be played/paused from anywhere on the page. The following audio files are present: <br/>
**tone_click** - a phone hangup 'click' noise.<br/>
**tone_0** - a phone when dialing 0<br/>
**tone_1** - a phone when dialing 1<br/>
**tone_2** - a phone when dialing 2<br/>
**tone_3** - a phone when dialing 3<br/>
**tone_4** - a phone when dialing 4<br/>
**tone_5** - a phone when dialing 5<br/>
**tone_6** - a phone when dialing 6<br/>
**tone_7** - a phone when dialing 7<br/>
**tone_8** - a phone when dialing 8<br/>
**tone_9** - a phone when dialing 9<br/>
**tone_busy** - a phone when busy<br/>
**tone_pound** - a phone when dialing \#<br/>
**tone_ringback** - a phone when a call is connecting<br/>
**tone_star** - a phone when dialing \*<br/>
**tone_ringtone** - a sample phone ringtone<br/>

In order to replace these files:
#### If .ogg files are used
Simply replace the file using the same name. The new file will be used instead of the original
#### If other file extensions are used:
See the section on **Configuring url-loader for different file types** above. Once this has been completed, add the new files to the `assets` folder. Change the `import` statements in the [AudioController](https://github.com/QuinnBast/SaskTel-Communication-Portal/blob/RTCNewUi/frontend/js/comps/AudioController.jsx) file to reference the new files that have been added. By changing the imports, the new tones should play. <br/>
If the old tones will still be used, add a new `import` statement and import the audio file. In the `play(toneName, looped){...}` function, add a `case` statement to the switch which will generate a new audio for the file you have added. When you want your audio to play, use `AudioController.play('MyAudioName`, shouldAudioLoop);`. Most sounds are generated in the [Sip module](https://github.com/QuinnBast/SaskTel-Communication-Portal/blob/master/frontend/js/comps/Sip.jsx)

# <a name="sip"/>SIP Configuration

In order to use the SIP component, SIP needs to be configured in the [config.js](https://github.com/QuinnBast/SaskTel-Communication-Portal/blob/master/frontend/js/config/config.js.example) file. <br/>**Note:** The repository provides a `config.js.example` file. This file should be copied, and `.example` should be removed from the filename in order for the javascript files to recognize the configuration file.

The SIP configuration file has the following configuration options:

| Configuration Name | Description | Example |
| --- | --- | --- |
|**domain**|The domain name of the SIP connection|"yourDomain.com:optionalPort"|
|**authorization_user_uri**|The domain that is appended to the end of a user's username when authenticating with the user agent. Usually the same as the domain, however, it could be different.|"authDomain.com"|
|**password**|The password to access the SIP connection|"yourPassword"|
|**websocketsServer**|The web socket server to enable an RTC connection to take place.|"wss://domain:port"|
|**stunServer**|The stun server to allow you to discover your own IP.|"stun:domain:port"|