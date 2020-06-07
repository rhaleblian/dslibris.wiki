# Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`App`](#classApp) | Main application.
`class `[`Book`](#classBook) | Encapsulates metadata and [Page](#classPage) vector for a single book.
`class `[`Button`](#classButton) | A very simple button with a text label.
`class `[`Cache`](#classCache) | Homemade glyph cache.
`class `[`Page`](#classPage) | A [Page](#classPage) stores the flowed output from the XML parse and is equipped to render a full left and right screen of text.
`class `[`Prefs`](#classPrefs) | 
`class `[`Text`](#classText) | Typesetter singleton that provides all text rendering services.
`struct `[`button_t`](#structbutton__t) | 
`struct `[`coord_t`](#structcoord__t) | 
`struct `[`epub_data_t`](#structepub__data__t) | 
`struct `[`epub_item`](#structepub__item) | 
`struct `[`epub_itemref`](#structepub__itemref) | 
`struct `[`FT_Freeables`](#structFT__Freeables) | 
`struct `[`parsedata_t`](#structparsedata__t) | Expat parsing state.
`struct `[`TextCache_`](#structTextCache__) | 
`struct `[`TextFaceRec_`](#structTextFaceRec__) | 
`struct `[`tm_unz_s`](#structtm__unz__s) | 
`struct `[`unz_file_info_s`](#structunz__file__info__s) | 
`struct `[`unz_file_pos_s`](#structunz__file__pos__s) | 
`struct `[`unz_global_info_s`](#structunz__global__info__s) | 
`struct `[`zlib_filefunc_def_s`](#structzlib__filefunc__def__s) | 

# class `App` <a id="classApp"></a>

Main application.

\detail Top-level singleton class that handles application initialization,
 interaction loop, drawing everything but text, and logging.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Text`](#classText)` * `[`ts`](#classApp_1a555e550e34b01fe662cef1c64c192c66) | 
`public `[`Prefs`](#classPrefs)` `[`myprefs`](#classApp_1aec9ff2de4fe9f3aa540256334bedc5a0) | 
`public `[`Prefs`](#classPrefs)` * `[`prefs`](#classApp_1ab8fbe07b13442d68f3d547f4db3d51ab) | 
`public u8 `[`brightness`](#classApp_1ada8c23389dfead3481fc3fcd414d1f55) | 
`public u8 `[`mode`](#classApp_1aa979ba89a48729a75f0c3cb5927914e8) | 4 levels for the Lite.
`public string `[`fontdir`](#classApp_1abcfe9206c568bd945522c180789f616b) | Are we in book or browser mode?
`public bool `[`console`](#classApp_1a24cb622ac767c80577b0102b1ab0dbc6) | Default location to search for TTFs.
`public u16 `[`up`](#classApp_1a31663a179c45759ccb136b0b358dc071) | 
`public u16 `[`down`](#classApp_1a8ad17cb53d16b98a8a260fd6769eb2f4) | 
`public u16 `[`left`](#classApp_1a439c4144eaca40e9af3d8b9072ac2939) | 
`public u16 `[`right`](#classApp_1a3781fc9817fede4ffbb6880d94625b32) | 
`public u16 `[`l`](#classApp_1a2eec72ab7c0ade49a582b76f9262882e) | 
`public u16 `[`r`](#classApp_1a57a55eef04aa846eaf0593af10de2a86) | 
`public u16 `[`a`](#classApp_1ada1900de6a33db556e49f8d97111fbaa) | 
`public u16 `[`b`](#classApp_1a4d5bfc832946dd92c468c4c8e37f108d) | 
`public u16 `[`x`](#classApp_1acaa205f6f1c5dfe2f388a7bd18f0e286) | 
`public u16 `[`y`](#classApp_1ab8ccb0411922d45df0371d65631e8d3c) | 
`public u16 `[`start`](#classApp_1aa4eef7fc9cd761e7d46ff67cf1ed66fb) | 
`public u16 `[`select`](#classApp_1aa0cf85ad7994822f505f6873e1daee8b) | 
`public uint32 `[`downrepeat`](#classApp_1a355e6feafa46d713a8b3603b53b38ad0) | 
`public struct App::@0 `[`key`](#classApp_1a49ce79be2ccd079ff8711676e5ca0d5c) | Can we print to console at the moment?
`public vector< `[`Button`](#classButton)` * > `[`buttons`](#classApp_1a9d195db8bf5e2ae4234a3bedfc4c7c4d) | 
`public `[`Button`](#classButton)` `[`buttonprev`](#classApp_1ae74482cf9c5845479e1ea501d7f706a8) | 
`public `[`Button`](#classButton)` `[`buttonnext`](#classApp_1afcedc57c5edb47c6cc70cab57a1a778e) | 
`public `[`Button`](#classButton)` `[`buttonprefs`](#classApp_1a7cf4c551568cd847a53fc8efd09f8d8a) | 
`public u8 `[`browserstart`](#classApp_1ae8faf4036b7826713915f792730bf488) | index into book vector denoting first book visible on library screen.
`public string `[`bookdir`](#classApp_1abf734b4bcf96749490e558ad0ece6183) | 
`public vector< `[`Book`](#classBook)` * > `[`books`](#classApp_1a3a96022ff7cdb9962a4fb7e2ef56c137) | Search here for XHTML.
`public u8 `[`bookcount`](#classApp_1a745f5c4d98f8c2bb593d9418981031b2) | 
`public `[`Book`](#classBook)` * `[`bookselected`](#classApp_1a1089f4c1a71d197b8bee923c8bbd93fb) | which book is currently selected in browser?
`public `[`Book`](#classBook)` * `[`bookcurrent`](#classApp_1a4b6d764c88576fbef55130cbc18498ab) | which book is currently being read?
`public bool `[`reopen`](#classApp_1a41f1a3d1b61406a21e090015a303dd77) | reopen book from last session on startup?
`public bool `[`cache`](#classApp_1a09733560793e34e8a92e5c86ad424c4e) | Write baked text to cache?
`public `[`parsedata_t`](#structparsedata__t)` `[`parsedata`](#classApp_1aeaa272e8331c0ec5d86586053ace9fb1) | user data block passed to expat callbacks.
`public vector< u16 > `[`pageindices`](#classApp_1aa995cc7f09b7957823856f5cd76880b7) | not used yet; will contain pagination indices for caching.
`public u8 `[`orientation`](#classApp_1a389687104ec812ca00760dbff9853432) | 
`public u8 `[`paraspacing`](#classApp_1ab959d8dcc5518e715d56fc6026b72675) | 
`public u8 `[`paraindent`](#classApp_1a0a50d11b9df45de2cffd4685be681e5b) | 
`public `[`Button`](#classButton)` `[`prefsButtonBooks`](#classApp_1ae5de03dd352725a35328e4844e88d7ec) | 
`public `[`Button`](#classButton)` `[`prefsButtonFonts`](#classApp_1a5061ff1913900749aed254aadb47e6a6) | 
`public `[`Button`](#classButton)` `[`prefsButtonFont`](#classApp_1a3d4ef33b32b7dd0a0504c410675f1f0d) | 
`public `[`Button`](#classButton)` `[`prefsButtonFontBold`](#classApp_1a373f9d8625109619f4cec424227e428a) | 
`public `[`Button`](#classButton)` `[`prefsButtonFontItalic`](#classApp_1a3de4d8fff6161c31f24f145053686f41) | 
`public `[`Button`](#classButton)` `[`prefsButtonFontSize`](#classApp_1a2d6b1f7e9730a895588984a0d5e68f0a) | 
`public `[`Button`](#classButton)` `[`prefsButtonParaspacing`](#classApp_1a6988b476f8508f6812ef53726e8b6ec5) | 
`public `[`Button`](#classButton)` * `[`prefsButtons`](#classApp_1a813b0bafd0fc9242afb906e3bcf6fb81) | 
`public u8 `[`prefsSelected`](#classApp_1a2e6c0a6284f1cc05d321709bf13e9523) | 
`public unsigned int `[`fontSelected`](#classApp_1a2ea101c7ad7de7aa32455cd9db581fcc) | 
`public unsigned int `[`fontPage`](#classApp_1aa883825be442a3d6c75e1b8e383d7310) | 
`public vector< `[`Button`](#classButton)` * > `[`fontButtons`](#classApp_1ad4ffa6722798263718b810040d17ef59) | 
`public  `[`App`](#classApp_1acb8cbf3e285b91d0170ffe87df5989c5)`()` | 
`public  `[`~App`](#classApp_1a34f1f253b1cef5f4ecbac66eaf6964ec)`()` | 
`public void `[`CycleBrightness`](#classApp_1ae5d94512c77046c6210e1496dda7aa5e)`()` | in App.cpp
`public void `[`PrintStatus`](#classApp_1a522202b3cfedb309876a4042ab6339d1)`(const char * msg)` | 
`public void `[`PrintStatus`](#classApp_1a1208dcc0f651a71ec3ccc0a16238f872)`(string msg)` | 
`public void `[`Flip`](#classApp_1a1206018db8d77fe5e9b5ee4ceeffe8fe)`()` | 
`public void `[`SetProgress`](#classApp_1ad21683b275cccbf7787e8392190a8e6a)`(int amount)` | 
`public void `[`UpdateClock`](#classApp_1a2964152f213c623b90d6de77011bfa6b)`()` | 
`public void `[`Log`](#classApp_1ae938ef33ed3e1825287057ca313da1ca)`(const char *)` | 
`public void `[`Log`](#classApp_1a9ec8a2e17f8524ca17bfa2ea612cf04d)`(const char * format,const char * msg)` | 
`public void `[`Log`](#classApp_1a67987934574ababcd60964209e9b6f24)`(const std::string)` | 
`public void `[`Log`](#classApp_1a7e88ceb7edc3f98aebec606d105468c8)`(const char * format,const int value)` | 
`public int `[`Run`](#classApp_1af5294c2710b9e4bc1c01508aafc937cc)`(void)` | 
`public bool `[`parse_in`](#classApp_1ac403ae48621377e4ce632c6853a3edbf)`(`[`parsedata_t`](#structparsedata__t)` * data,context_t context)` | 
`public void `[`parse_init`](#classApp_1afa86c2b2f1a2bf355eb7e3842bda28af)`(`[`parsedata_t`](#structparsedata__t)` * data)` | 
`public context_t `[`parse_pop`](#classApp_1a2b07c05fdfe259947b528eb18b648d2d)`(`[`parsedata_t`](#structparsedata__t)` * data)` | 
`public void `[`parse_error`](#classApp_1ad7d0b97e3330015f276db4297cfc0d07)`(XML_ParserStruct * ps)` | 
`public void `[`parse_push`](#classApp_1ad17b582414b730053312f87fa27cb6e5)`(`[`parsedata_t`](#structparsedata__t)` * data,context_t context)` | 
`public void `[`HandleEventInBrowser`](#classApp_1a3c26d5ac15e1e0d4e14ea8c40eb675f4)`()` | in App_Browser.cpp
`public void `[`browser_init`](#classApp_1a5df37f26d4aafe4a359662f87e1eb3e8)`(void)` | 
`public void `[`browser_draw`](#classApp_1aee81cd5e53bd93dcba122ddfeccc96b4)`(void)` | 
`public void `[`browser_nextpage`](#classApp_1aa2571d48249da609d4cd7811cc04909a)`(void)` | 
`public void `[`browser_prevpage`](#classApp_1a37310fcd3424ac0971bc7cf379d90041)`(void)` | 
`public void `[`browser_redraw`](#classApp_1aa52a051bc6b7a1fc4140d6ae2bab339a)`(void)` | 
`public void `[`HandleEventInBook`](#classApp_1a4f5f65511196059eeea50f5e407da8c8)`()` | in App_Book.cpp
`public int `[`GetBookIndex`](#classApp_1aed671d541625b3237162919c7d298c65)`(`[`Book`](#classBook)` *)` | 
`public void `[`AttemptBookOpen`](#classApp_1a1ba9cf1617f0ae68394d14c34e3daac5)`()` | 
`public u8 `[`OpenBook`](#classApp_1a72dff0003d3fb0bba1a14ee20517fad5)`(void)` | 
`public void `[`HandleEventInPrefs`](#classApp_1a1ae03498fbc6fd578a6005f56beb5788)`()` | in App_Prefs.cpps
`public void `[`PrefsInit`](#classApp_1a7e87e02c58bcdc7ac90940faac952d68)`()` | 
`public void `[`PrefsDraw`](#classApp_1a20e8b2f1473d802abb194cd3f940b043)`()` | 
`public void `[`PrefsDraw`](#classApp_1a58c6e5f0c1b66bd74d8cedd4e558fae5)`(bool redraw)` | 
`public void `[`PrefsButton`](#classApp_1a431b1996d6adb0ddb50f9dbfb176836b)`()` | 
`public void `[`PrefsIncreasePixelSize`](#classApp_1a11311a60e1e4dd455bac38910ab29025)`()` | 
`public void `[`PrefsDecreasePixelSize`](#classApp_1aba710f585dbf19d4a1f1c85b2b64a8bc)`()` | 
`public void `[`PrefsIncreaseParaspacing`](#classApp_1a833e7f073b00eef126df578a4e461e06)`()` | 
`public void `[`PrefsDecreaseParaspacing`](#classApp_1a51da1a24758dbc0c8a0c07ee2d6b3fac)`()` | 
`public void `[`PrefsRefreshButtonFont`](#classApp_1acf924bad1de0bb2604703571ca4fa5e0)`()` | 
`public void `[`PrefsRefreshButtonFontBold`](#classApp_1a2bc825ed696fe4943a5195264557ec17)`()` | 
`public void `[`PrefsRefreshButtonFontItalic`](#classApp_1a1841139b0c93549d079b048c9ef6f0ab)`()` | 
`public void `[`PrefsRefreshButtonFontSize`](#classApp_1a8e1c520aa054429268e1addf548dc890)`()` | 
`public void `[`PrefsRefreshButtonParaspacing`](#classApp_1a48271cbbe63fc69c677cd919d9166550)`()` | 
`public void `[`HandleEventInFont`](#classApp_1a43990e7d4c69476566c8ee09c85235db)`()` | in App_Font.cpp
`public void `[`FontInit`](#classApp_1a3eeb84e2244302364da63a1e07f70723)`()` | 
`public void `[`FontDeinit`](#classApp_1aa690b90ae820cfbdb3bd40c14b437384)`()` | 
`public void `[`FontDraw`](#classApp_1a115fb34ceaf82c36973327e203a55dfd)`()` | 
`public void `[`FontDraw`](#classApp_1a61f72d225b53753a1ce4a5ab1a5a51f1)`(bool redraw)` | 
`public void `[`FontNextPage`](#classApp_1adafef0801a3c78dfdb6b88315ca6e06c)`()` | 
`public void `[`FontPreviousPage`](#classApp_1af81ab900425c5ca11ff33fb893326054)`()` | 
`public void `[`FontButton`](#classApp_1abf6a6a028949523d773de3ac0d512cdc)`()` | 

## Members

#### `public `[`Text`](#classText)` * `[`ts`](#classApp_1a555e550e34b01fe662cef1c64c192c66) <a id="classApp_1a555e550e34b01fe662cef1c64c192c66"></a>

#### `public `[`Prefs`](#classPrefs)` `[`myprefs`](#classApp_1aec9ff2de4fe9f3aa540256334bedc5a0) <a id="classApp_1aec9ff2de4fe9f3aa540256334bedc5a0"></a>

#### `public `[`Prefs`](#classPrefs)` * `[`prefs`](#classApp_1ab8fbe07b13442d68f3d547f4db3d51ab) <a id="classApp_1ab8fbe07b13442d68f3d547f4db3d51ab"></a>

#### `public u8 `[`brightness`](#classApp_1ada8c23389dfead3481fc3fcd414d1f55) <a id="classApp_1ada8c23389dfead3481fc3fcd414d1f55"></a>

#### `public u8 `[`mode`](#classApp_1aa979ba89a48729a75f0c3cb5927914e8) <a id="classApp_1aa979ba89a48729a75f0c3cb5927914e8"></a>

4 levels for the Lite.

#### `public string `[`fontdir`](#classApp_1abcfe9206c568bd945522c180789f616b) <a id="classApp_1abcfe9206c568bd945522c180789f616b"></a>

Are we in book or browser mode?

#### `public bool `[`console`](#classApp_1a24cb622ac767c80577b0102b1ab0dbc6) <a id="classApp_1a24cb622ac767c80577b0102b1ab0dbc6"></a>

Default location to search for TTFs.

#### `public u16 `[`up`](#classApp_1a31663a179c45759ccb136b0b358dc071) <a id="classApp_1a31663a179c45759ccb136b0b358dc071"></a>

#### `public u16 `[`down`](#classApp_1a8ad17cb53d16b98a8a260fd6769eb2f4) <a id="classApp_1a8ad17cb53d16b98a8a260fd6769eb2f4"></a>

#### `public u16 `[`left`](#classApp_1a439c4144eaca40e9af3d8b9072ac2939) <a id="classApp_1a439c4144eaca40e9af3d8b9072ac2939"></a>

#### `public u16 `[`right`](#classApp_1a3781fc9817fede4ffbb6880d94625b32) <a id="classApp_1a3781fc9817fede4ffbb6880d94625b32"></a>

#### `public u16 `[`l`](#classApp_1a2eec72ab7c0ade49a582b76f9262882e) <a id="classApp_1a2eec72ab7c0ade49a582b76f9262882e"></a>

#### `public u16 `[`r`](#classApp_1a57a55eef04aa846eaf0593af10de2a86) <a id="classApp_1a57a55eef04aa846eaf0593af10de2a86"></a>

#### `public u16 `[`a`](#classApp_1ada1900de6a33db556e49f8d97111fbaa) <a id="classApp_1ada1900de6a33db556e49f8d97111fbaa"></a>

#### `public u16 `[`b`](#classApp_1a4d5bfc832946dd92c468c4c8e37f108d) <a id="classApp_1a4d5bfc832946dd92c468c4c8e37f108d"></a>

#### `public u16 `[`x`](#classApp_1acaa205f6f1c5dfe2f388a7bd18f0e286) <a id="classApp_1acaa205f6f1c5dfe2f388a7bd18f0e286"></a>

#### `public u16 `[`y`](#classApp_1ab8ccb0411922d45df0371d65631e8d3c) <a id="classApp_1ab8ccb0411922d45df0371d65631e8d3c"></a>

#### `public u16 `[`start`](#classApp_1aa4eef7fc9cd761e7d46ff67cf1ed66fb) <a id="classApp_1aa4eef7fc9cd761e7d46ff67cf1ed66fb"></a>

#### `public u16 `[`select`](#classApp_1aa0cf85ad7994822f505f6873e1daee8b) <a id="classApp_1aa0cf85ad7994822f505f6873e1daee8b"></a>

#### `public uint32 `[`downrepeat`](#classApp_1a355e6feafa46d713a8b3603b53b38ad0) <a id="classApp_1a355e6feafa46d713a8b3603b53b38ad0"></a>

#### `public struct App::@0 `[`key`](#classApp_1a49ce79be2ccd079ff8711676e5ca0d5c) <a id="classApp_1a49ce79be2ccd079ff8711676e5ca0d5c"></a>

Can we print to console at the moment?

key functions are remappable to support screen flipping.

#### `public vector< `[`Button`](#classButton)` * > `[`buttons`](#classApp_1a9d195db8bf5e2ae4234a3bedfc4c7c4d) <a id="classApp_1a9d195db8bf5e2ae4234a3bedfc4c7c4d"></a>

#### `public `[`Button`](#classButton)` `[`buttonprev`](#classApp_1ae74482cf9c5845479e1ea501d7f706a8) <a id="classApp_1ae74482cf9c5845479e1ea501d7f706a8"></a>

#### `public `[`Button`](#classButton)` `[`buttonnext`](#classApp_1afcedc57c5edb47c6cc70cab57a1a778e) <a id="classApp_1afcedc57c5edb47c6cc70cab57a1a778e"></a>

#### `public `[`Button`](#classButton)` `[`buttonprefs`](#classApp_1a7cf4c551568cd847a53fc8efd09f8d8a) <a id="classApp_1a7cf4c551568cd847a53fc8efd09f8d8a"></a>

#### `public u8 `[`browserstart`](#classApp_1ae8faf4036b7826713915f792730bf488) <a id="classApp_1ae8faf4036b7826713915f792730bf488"></a>

index into book vector denoting first book visible on library screen.

Buttons on browser bottom.

#### `public string `[`bookdir`](#classApp_1abf734b4bcf96749490e558ad0ece6183) <a id="classApp_1abf734b4bcf96749490e558ad0ece6183"></a>

#### `public vector< `[`Book`](#classBook)` * > `[`books`](#classApp_1a3a96022ff7cdb9962a4fb7e2ef56c137) <a id="classApp_1a3a96022ff7cdb9962a4fb7e2ef56c137"></a>

Search here for XHTML.

#### `public u8 `[`bookcount`](#classApp_1a745f5c4d98f8c2bb593d9418981031b2) <a id="classApp_1a745f5c4d98f8c2bb593d9418981031b2"></a>

#### `public `[`Book`](#classBook)` * `[`bookselected`](#classApp_1a1089f4c1a71d197b8bee923c8bbd93fb) <a id="classApp_1a1089f4c1a71d197b8bee923c8bbd93fb"></a>

which book is currently selected in browser?

#### `public `[`Book`](#classBook)` * `[`bookcurrent`](#classApp_1a4b6d764c88576fbef55130cbc18498ab) <a id="classApp_1a4b6d764c88576fbef55130cbc18498ab"></a>

which book is currently being read?

#### `public bool `[`reopen`](#classApp_1a41f1a3d1b61406a21e090015a303dd77) <a id="classApp_1a41f1a3d1b61406a21e090015a303dd77"></a>

reopen book from last session on startup?

#### `public bool `[`cache`](#classApp_1a09733560793e34e8a92e5c86ad424c4e) <a id="classApp_1a09733560793e34e8a92e5c86ad424c4e"></a>

Write baked text to cache?

#### `public `[`parsedata_t`](#structparsedata__t)` `[`parsedata`](#classApp_1aeaa272e8331c0ec5d86586053ace9fb1) <a id="classApp_1aeaa272e8331c0ec5d86586053ace9fb1"></a>

user data block passed to expat callbacks.

#### `public vector< u16 > `[`pageindices`](#classApp_1aa995cc7f09b7957823856f5cd76880b7) <a id="classApp_1aa995cc7f09b7957823856f5cd76880b7"></a>

not used yet; will contain pagination indices for caching.

#### `public u8 `[`orientation`](#classApp_1a389687104ec812ca00760dbff9853432) <a id="classApp_1a389687104ec812ca00760dbff9853432"></a>

#### `public u8 `[`paraspacing`](#classApp_1ab959d8dcc5518e715d56fc6026b72675) <a id="classApp_1ab959d8dcc5518e715d56fc6026b72675"></a>

#### `public u8 `[`paraindent`](#classApp_1a0a50d11b9df45de2cffd4685be681e5b) <a id="classApp_1a0a50d11b9df45de2cffd4685be681e5b"></a>

#### `public `[`Button`](#classButton)` `[`prefsButtonBooks`](#classApp_1ae5de03dd352725a35328e4844e88d7ec) <a id="classApp_1ae5de03dd352725a35328e4844e88d7ec"></a>

#### `public `[`Button`](#classButton)` `[`prefsButtonFonts`](#classApp_1a5061ff1913900749aed254aadb47e6a6) <a id="classApp_1a5061ff1913900749aed254aadb47e6a6"></a>

#### `public `[`Button`](#classButton)` `[`prefsButtonFont`](#classApp_1a3d4ef33b32b7dd0a0504c410675f1f0d) <a id="classApp_1a3d4ef33b32b7dd0a0504c410675f1f0d"></a>

#### `public `[`Button`](#classButton)` `[`prefsButtonFontBold`](#classApp_1a373f9d8625109619f4cec424227e428a) <a id="classApp_1a373f9d8625109619f4cec424227e428a"></a>

#### `public `[`Button`](#classButton)` `[`prefsButtonFontItalic`](#classApp_1a3de4d8fff6161c31f24f145053686f41) <a id="classApp_1a3de4d8fff6161c31f24f145053686f41"></a>

#### `public `[`Button`](#classButton)` `[`prefsButtonFontSize`](#classApp_1a2d6b1f7e9730a895588984a0d5e68f0a) <a id="classApp_1a2d6b1f7e9730a895588984a0d5e68f0a"></a>

#### `public `[`Button`](#classButton)` `[`prefsButtonParaspacing`](#classApp_1a6988b476f8508f6812ef53726e8b6ec5) <a id="classApp_1a6988b476f8508f6812ef53726e8b6ec5"></a>

#### `public `[`Button`](#classButton)` * `[`prefsButtons`](#classApp_1a813b0bafd0fc9242afb906e3bcf6fb81) <a id="classApp_1a813b0bafd0fc9242afb906e3bcf6fb81"></a>

#### `public u8 `[`prefsSelected`](#classApp_1a2e6c0a6284f1cc05d321709bf13e9523) <a id="classApp_1a2e6c0a6284f1cc05d321709bf13e9523"></a>

#### `public unsigned int `[`fontSelected`](#classApp_1a2ea101c7ad7de7aa32455cd9db581fcc) <a id="classApp_1a2ea101c7ad7de7aa32455cd9db581fcc"></a>

#### `public unsigned int `[`fontPage`](#classApp_1aa883825be442a3d6c75e1b8e383d7310) <a id="classApp_1aa883825be442a3d6c75e1b8e383d7310"></a>

#### `public vector< `[`Button`](#classButton)` * > `[`fontButtons`](#classApp_1ad4ffa6722798263718b810040d17ef59) <a id="classApp_1ad4ffa6722798263718b810040d17ef59"></a>

#### `public  `[`App`](#classApp_1acb8cbf3e285b91d0170ffe87df5989c5)`()` <a id="classApp_1acb8cbf3e285b91d0170ffe87df5989c5"></a>

#### `public  `[`~App`](#classApp_1a34f1f253b1cef5f4ecbac66eaf6964ec)`()` <a id="classApp_1a34f1f253b1cef5f4ecbac66eaf6964ec"></a>

#### `public void `[`CycleBrightness`](#classApp_1ae5d94512c77046c6210e1496dda7aa5e)`()` <a id="classApp_1ae5d94512c77046c6210e1496dda7aa5e"></a>

in App.cpp

#### `public void `[`PrintStatus`](#classApp_1a522202b3cfedb309876a4042ab6339d1)`(const char * msg)` <a id="classApp_1a522202b3cfedb309876a4042ab6339d1"></a>

#### `public void `[`PrintStatus`](#classApp_1a1208dcc0f651a71ec3ccc0a16238f872)`(string msg)` <a id="classApp_1a1208dcc0f651a71ec3ccc0a16238f872"></a>

#### `public void `[`Flip`](#classApp_1a1206018db8d77fe5e9b5ee4ceeffe8fe)`()` <a id="classApp_1a1206018db8d77fe5e9b5ee4ceeffe8fe"></a>

#### `public void `[`SetProgress`](#classApp_1ad21683b275cccbf7787e8392190a8e6a)`(int amount)` <a id="classApp_1ad21683b275cccbf7787e8392190a8e6a"></a>

#### `public void `[`UpdateClock`](#classApp_1a2964152f213c623b90d6de77011bfa6b)`()` <a id="classApp_1a2964152f213c623b90d6de77011bfa6b"></a>

#### `public void `[`Log`](#classApp_1ae938ef33ed3e1825287057ca313da1ca)`(const char *)` <a id="classApp_1ae938ef33ed3e1825287057ca313da1ca"></a>

#### `public void `[`Log`](#classApp_1a9ec8a2e17f8524ca17bfa2ea612cf04d)`(const char * format,const char * msg)` <a id="classApp_1a9ec8a2e17f8524ca17bfa2ea612cf04d"></a>

#### `public void `[`Log`](#classApp_1a67987934574ababcd60964209e9b6f24)`(const std::string)` <a id="classApp_1a67987934574ababcd60964209e9b6f24"></a>

#### `public void `[`Log`](#classApp_1a7e88ceb7edc3f98aebec606d105468c8)`(const char * format,const int value)` <a id="classApp_1a7e88ceb7edc3f98aebec606d105468c8"></a>

#### `public int `[`Run`](#classApp_1af5294c2710b9e4bc1c01508aafc937cc)`(void)` <a id="classApp_1af5294c2710b9e4bc1c01508aafc937cc"></a>

#### `public bool `[`parse_in`](#classApp_1ac403ae48621377e4ce632c6853a3edbf)`(`[`parsedata_t`](#structparsedata__t)` * data,context_t context)` <a id="classApp_1ac403ae48621377e4ce632c6853a3edbf"></a>

#### `public void `[`parse_init`](#classApp_1afa86c2b2f1a2bf355eb7e3842bda28af)`(`[`parsedata_t`](#structparsedata__t)` * data)` <a id="classApp_1afa86c2b2f1a2bf355eb7e3842bda28af"></a>

#### `public context_t `[`parse_pop`](#classApp_1a2b07c05fdfe259947b528eb18b648d2d)`(`[`parsedata_t`](#structparsedata__t)` * data)` <a id="classApp_1a2b07c05fdfe259947b528eb18b648d2d"></a>

#### `public void `[`parse_error`](#classApp_1ad7d0b97e3330015f276db4297cfc0d07)`(XML_ParserStruct * ps)` <a id="classApp_1ad7d0b97e3330015f276db4297cfc0d07"></a>

#### `public void `[`parse_push`](#classApp_1ad17b582414b730053312f87fa27cb6e5)`(`[`parsedata_t`](#structparsedata__t)` * data,context_t context)` <a id="classApp_1ad17b582414b730053312f87fa27cb6e5"></a>

#### `public void `[`HandleEventInBrowser`](#classApp_1a3c26d5ac15e1e0d4e14ea8c40eb675f4)`()` <a id="classApp_1a3c26d5ac15e1e0d4e14ea8c40eb675f4"></a>

in App_Browser.cpp

#### `public void `[`browser_init`](#classApp_1a5df37f26d4aafe4a359662f87e1eb3e8)`(void)` <a id="classApp_1a5df37f26d4aafe4a359662f87e1eb3e8"></a>

#### `public void `[`browser_draw`](#classApp_1aee81cd5e53bd93dcba122ddfeccc96b4)`(void)` <a id="classApp_1aee81cd5e53bd93dcba122ddfeccc96b4"></a>

#### `public void `[`browser_nextpage`](#classApp_1aa2571d48249da609d4cd7811cc04909a)`(void)` <a id="classApp_1aa2571d48249da609d4cd7811cc04909a"></a>

#### `public void `[`browser_prevpage`](#classApp_1a37310fcd3424ac0971bc7cf379d90041)`(void)` <a id="classApp_1a37310fcd3424ac0971bc7cf379d90041"></a>

#### `public void `[`browser_redraw`](#classApp_1aa52a051bc6b7a1fc4140d6ae2bab339a)`(void)` <a id="classApp_1aa52a051bc6b7a1fc4140d6ae2bab339a"></a>

#### `public void `[`HandleEventInBook`](#classApp_1a4f5f65511196059eeea50f5e407da8c8)`()` <a id="classApp_1a4f5f65511196059eeea50f5e407da8c8"></a>

in App_Book.cpp

#### `public int `[`GetBookIndex`](#classApp_1aed671d541625b3237162919c7d298c65)`(`[`Book`](#classBook)` *)` <a id="classApp_1aed671d541625b3237162919c7d298c65"></a>

#### `public void `[`AttemptBookOpen`](#classApp_1a1ba9cf1617f0ae68394d14c34e3daac5)`()` <a id="classApp_1a1ba9cf1617f0ae68394d14c34e3daac5"></a>

#### `public u8 `[`OpenBook`](#classApp_1a72dff0003d3fb0bba1a14ee20517fad5)`(void)` <a id="classApp_1a72dff0003d3fb0bba1a14ee20517fad5"></a>

#### `public void `[`HandleEventInPrefs`](#classApp_1a1ae03498fbc6fd578a6005f56beb5788)`()` <a id="classApp_1a1ae03498fbc6fd578a6005f56beb5788"></a>

in App_Prefs.cpps

#### `public void `[`PrefsInit`](#classApp_1a7e87e02c58bcdc7ac90940faac952d68)`()` <a id="classApp_1a7e87e02c58bcdc7ac90940faac952d68"></a>

#### `public void `[`PrefsDraw`](#classApp_1a20e8b2f1473d802abb194cd3f940b043)`()` <a id="classApp_1a20e8b2f1473d802abb194cd3f940b043"></a>

#### `public void `[`PrefsDraw`](#classApp_1a58c6e5f0c1b66bd74d8cedd4e558fae5)`(bool redraw)` <a id="classApp_1a58c6e5f0c1b66bd74d8cedd4e558fae5"></a>

#### `public void `[`PrefsButton`](#classApp_1a431b1996d6adb0ddb50f9dbfb176836b)`()` <a id="classApp_1a431b1996d6adb0ddb50f9dbfb176836b"></a>

#### `public void `[`PrefsIncreasePixelSize`](#classApp_1a11311a60e1e4dd455bac38910ab29025)`()` <a id="classApp_1a11311a60e1e4dd455bac38910ab29025"></a>

#### `public void `[`PrefsDecreasePixelSize`](#classApp_1aba710f585dbf19d4a1f1c85b2b64a8bc)`()` <a id="classApp_1aba710f585dbf19d4a1f1c85b2b64a8bc"></a>

#### `public void `[`PrefsIncreaseParaspacing`](#classApp_1a833e7f073b00eef126df578a4e461e06)`()` <a id="classApp_1a833e7f073b00eef126df578a4e461e06"></a>

#### `public void `[`PrefsDecreaseParaspacing`](#classApp_1a51da1a24758dbc0c8a0c07ee2d6b3fac)`()` <a id="classApp_1a51da1a24758dbc0c8a0c07ee2d6b3fac"></a>

#### `public void `[`PrefsRefreshButtonFont`](#classApp_1acf924bad1de0bb2604703571ca4fa5e0)`()` <a id="classApp_1acf924bad1de0bb2604703571ca4fa5e0"></a>

#### `public void `[`PrefsRefreshButtonFontBold`](#classApp_1a2bc825ed696fe4943a5195264557ec17)`()` <a id="classApp_1a2bc825ed696fe4943a5195264557ec17"></a>

#### `public void `[`PrefsRefreshButtonFontItalic`](#classApp_1a1841139b0c93549d079b048c9ef6f0ab)`()` <a id="classApp_1a1841139b0c93549d079b048c9ef6f0ab"></a>

#### `public void `[`PrefsRefreshButtonFontSize`](#classApp_1a8e1c520aa054429268e1addf548dc890)`()` <a id="classApp_1a8e1c520aa054429268e1addf548dc890"></a>

#### `public void `[`PrefsRefreshButtonParaspacing`](#classApp_1a48271cbbe63fc69c677cd919d9166550)`()` <a id="classApp_1a48271cbbe63fc69c677cd919d9166550"></a>

#### `public void `[`HandleEventInFont`](#classApp_1a43990e7d4c69476566c8ee09c85235db)`()` <a id="classApp_1a43990e7d4c69476566c8ee09c85235db"></a>

in App_Font.cpp

#### `public void `[`FontInit`](#classApp_1a3eeb84e2244302364da63a1e07f70723)`()` <a id="classApp_1a3eeb84e2244302364da63a1e07f70723"></a>

#### `public void `[`FontDeinit`](#classApp_1aa690b90ae820cfbdb3bd40c14b437384)`()` <a id="classApp_1aa690b90ae820cfbdb3bd40c14b437384"></a>

#### `public void `[`FontDraw`](#classApp_1a115fb34ceaf82c36973327e203a55dfd)`()` <a id="classApp_1a115fb34ceaf82c36973327e203a55dfd"></a>

#### `public void `[`FontDraw`](#classApp_1a61f72d225b53753a1ce4a5ab1a5a51f1)`(bool redraw)` <a id="classApp_1a61f72d225b53753a1ce4a5ab1a5a51f1"></a>

#### `public void `[`FontNextPage`](#classApp_1adafef0801a3c78dfdb6b88315ca6e06c)`()` <a id="classApp_1adafef0801a3c78dfdb6b88315ca6e06c"></a>

#### `public void `[`FontPreviousPage`](#classApp_1af81ab900425c5ca11ff33fb893326054)`()` <a id="classApp_1af81ab900425c5ca11ff33fb893326054"></a>

#### `public void `[`FontButton`](#classApp_1abf6a6a028949523d773de3ac0d512cdc)`()` <a id="classApp_1abf6a6a028949523d773de3ac0d512cdc"></a>

# class `Book` <a id="classBook"></a>

Encapsulates metadata and [Page](#classPage) vector for a single book.

Bookmarks are in here too. [App](#classApp) maintains a vector of [Book](#classBook) to represent the available library.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public format_t `[`format`](#classBook_1a728f40ed95ef691b3bd239af49cc7f46) | 
`public  `[`Book`](#classBook_1a2eac9e235a08763158f78533f7a83e1f)`()` | 
`public  `[`~Book`](#classBook_1a0ba8eceb34ea1301bc08942e37824767)`()` | 
`public inline std::string * `[`GetAuthor`](#classBook_1acd25375ad12e946f7363de62b0139d6b)`()` | 
`public std::list< u16 > * `[`GetBookmarks`](#classBook_1a9b105a837ffabb010b1088f3f3a2d999)`(void)` | 
`public int `[`GetNextBookmark`](#classBook_1aedb5c4821b5c313954be7f3514efb0a4)`(void)` | 
`public int `[`GetPreviousBookmark`](#classBook_1a1931c55e9892aa2c50faf80d13caf492)`(void)` | 
`public int `[`GetNextBookmarkedPage`](#classBook_1ac5545a370a41fbc4ec3e9ec84605bdc7)`(void)` | 
`public int `[`GetPreviousBookmarkedPage`](#classBook_1abf5f6bc90ededaa9f4d1ff6ea0495d2c)`(void)` | 
`public const char * `[`GetFileName`](#classBook_1a7dbd2c3847cd8d71252853d822bc5403)`(void)` | 
`public const char * `[`GetFolderName`](#classBook_1a9bf9928e77d5fe29643ce9162c6cd84c)`(void)` | 
`public `[`Page`](#classPage)` * `[`GetPage`](#classBook_1aaead51f55923d5c7b1095b11aee5e6b3)`()` | 
`public `[`Page`](#classPage)` * `[`GetPage`](#classBook_1a35da3e13f01dd5d943fba68e14a177ed)`(int i)` | 
`public u16 `[`GetPageCount`](#classBook_1a19f9d185e36fad113f75bd9655f4aa0e)`()` | 
`public int `[`GetPosition`](#classBook_1a7cd1b7f6f5cf4377d6af1121c4664226)`(void)` | 
`public int `[`GetPosition`](#classBook_1ae407751b78eeebb8f017bed5906f1f4a)`(int offset)` | 
`public const char * `[`GetTitle`](#classBook_1a810f94c2134f04ad01b8681fdaf721f3)`()` | 
`public void `[`SetAuthor`](#classBook_1ad2efc4d39bdc887376265423d514a466)`(std::string & s)` | 
`public void `[`SetFileName`](#classBook_1a964196a2fd3445a4308857b9ea7a53e3)`(const char * filename)` | 
`public void `[`SetFolderName`](#classBook_1a521b85875095e1fe5a97034264577b23)`(const char * foldername)` | 
`public void `[`SetFolderName`](#classBook_1ae1803201c475f9068cda65ecd799e718)`(std::string & foldername)` | 
`public void `[`SetPage`](#classBook_1aedc482a405c6dc55ce9a2aa8ca0cac06)`(u16 index)` | 
`public void `[`SetPosition`](#classBook_1ac2ff1e360cbe00978155212dc081fc89)`(int pos)` | 
`public void `[`SetTitle`](#classBook_1a36ba92228cf43d87805d1736844cb5f9)`(const char * title)` | 
`public `[`Page`](#classPage)` * `[`AppendPage`](#classBook_1ade1695ea9d5e3caeb5f21ab0547afecf)`()` | 
`public `[`Page`](#classPage)` * `[`AdvancePage`](#classBook_1a09558bd00066e4345d9bbec041e21f13)`()` | 
`public `[`Page`](#classPage)` * `[`RetreatPage`](#classBook_1ae488851e0ae78d557da4bb32498c4dbd)`()` | 
`public void `[`Cache`](#classBook_1a216549471bb1a3e9b0307273994f75a8)`()` | 
`public void `[`Close`](#classBook_1a599499b98a5947d72348cb4d0fb2888b)`()` | 
`public u8 `[`Index`](#classBook_1a13f7cfec15d568c072fc74711c15fc22)`()` | 
`public void `[`IndexHTML`](#classBook_1a133fc1b34b390cec363730990d4b71df)`()` | 
`public u8 `[`Open`](#classBook_1a6af3adf1f2a9ae716ff31a7c3a344b1d)`()` | 
`public u8 `[`Parse`](#classBook_1a0a4ccdfbf15b82980144da0df6cad262)`(bool fulltext)` | 
`public int `[`ParseHTML`](#classBook_1a381ab60ba42c9a9a402fd41525e30a27)`()` | 
`public void `[`Restore`](#classBook_1af5f6020e12953cf045500465d8c2b19e)`()` | 

## Members

#### `public format_t `[`format`](#classBook_1a728f40ed95ef691b3bd239af49cc7f46) <a id="classBook_1a728f40ed95ef691b3bd239af49cc7f46"></a>

#### `public  `[`Book`](#classBook_1a2eac9e235a08763158f78533f7a83e1f)`()` <a id="classBook_1a2eac9e235a08763158f78533f7a83e1f"></a>

#### `public  `[`~Book`](#classBook_1a0ba8eceb34ea1301bc08942e37824767)`()` <a id="classBook_1a0ba8eceb34ea1301bc08942e37824767"></a>

#### `public inline std::string * `[`GetAuthor`](#classBook_1acd25375ad12e946f7363de62b0139d6b)`()` <a id="classBook_1acd25375ad12e946f7363de62b0139d6b"></a>

#### `public std::list< u16 > * `[`GetBookmarks`](#classBook_1a9b105a837ffabb010b1088f3f3a2d999)`(void)` <a id="classBook_1a9b105a837ffabb010b1088f3f3a2d999"></a>

#### `public int `[`GetNextBookmark`](#classBook_1aedb5c4821b5c313954be7f3514efb0a4)`(void)` <a id="classBook_1aedb5c4821b5c313954be7f3514efb0a4"></a>

#### `public int `[`GetPreviousBookmark`](#classBook_1a1931c55e9892aa2c50faf80d13caf492)`(void)` <a id="classBook_1a1931c55e9892aa2c50faf80d13caf492"></a>

#### `public int `[`GetNextBookmarkedPage`](#classBook_1ac5545a370a41fbc4ec3e9ec84605bdc7)`(void)` <a id="classBook_1ac5545a370a41fbc4ec3e9ec84605bdc7"></a>

#### `public int `[`GetPreviousBookmarkedPage`](#classBook_1abf5f6bc90ededaa9f4d1ff6ea0495d2c)`(void)` <a id="classBook_1abf5f6bc90ededaa9f4d1ff6ea0495d2c"></a>

#### `public const char * `[`GetFileName`](#classBook_1a7dbd2c3847cd8d71252853d822bc5403)`(void)` <a id="classBook_1a7dbd2c3847cd8d71252853d822bc5403"></a>

#### `public const char * `[`GetFolderName`](#classBook_1a9bf9928e77d5fe29643ce9162c6cd84c)`(void)` <a id="classBook_1a9bf9928e77d5fe29643ce9162c6cd84c"></a>

#### `public `[`Page`](#classPage)` * `[`GetPage`](#classBook_1aaead51f55923d5c7b1095b11aee5e6b3)`()` <a id="classBook_1aaead51f55923d5c7b1095b11aee5e6b3"></a>

#### `public `[`Page`](#classPage)` * `[`GetPage`](#classBook_1a35da3e13f01dd5d943fba68e14a177ed)`(int i)` <a id="classBook_1a35da3e13f01dd5d943fba68e14a177ed"></a>

#### `public u16 `[`GetPageCount`](#classBook_1a19f9d185e36fad113f75bd9655f4aa0e)`()` <a id="classBook_1a19f9d185e36fad113f75bd9655f4aa0e"></a>

#### `public int `[`GetPosition`](#classBook_1a7cd1b7f6f5cf4377d6af1121c4664226)`(void)` <a id="classBook_1a7cd1b7f6f5cf4377d6af1121c4664226"></a>

#### `public int `[`GetPosition`](#classBook_1ae407751b78eeebb8f017bed5906f1f4a)`(int offset)` <a id="classBook_1ae407751b78eeebb8f017bed5906f1f4a"></a>

#### `public const char * `[`GetTitle`](#classBook_1a810f94c2134f04ad01b8681fdaf721f3)`()` <a id="classBook_1a810f94c2134f04ad01b8681fdaf721f3"></a>

#### `public void `[`SetAuthor`](#classBook_1ad2efc4d39bdc887376265423d514a466)`(std::string & s)` <a id="classBook_1ad2efc4d39bdc887376265423d514a466"></a>

#### `public void `[`SetFileName`](#classBook_1a964196a2fd3445a4308857b9ea7a53e3)`(const char * filename)` <a id="classBook_1a964196a2fd3445a4308857b9ea7a53e3"></a>

#### `public void `[`SetFolderName`](#classBook_1a521b85875095e1fe5a97034264577b23)`(const char * foldername)` <a id="classBook_1a521b85875095e1fe5a97034264577b23"></a>

#### `public void `[`SetFolderName`](#classBook_1ae1803201c475f9068cda65ecd799e718)`(std::string & foldername)` <a id="classBook_1ae1803201c475f9068cda65ecd799e718"></a>

#### `public void `[`SetPage`](#classBook_1aedc482a405c6dc55ce9a2aa8ca0cac06)`(u16 index)` <a id="classBook_1aedc482a405c6dc55ce9a2aa8ca0cac06"></a>

#### `public void `[`SetPosition`](#classBook_1ac2ff1e360cbe00978155212dc081fc89)`(int pos)` <a id="classBook_1ac2ff1e360cbe00978155212dc081fc89"></a>

#### `public void `[`SetTitle`](#classBook_1a36ba92228cf43d87805d1736844cb5f9)`(const char * title)` <a id="classBook_1a36ba92228cf43d87805d1736844cb5f9"></a>

#### `public `[`Page`](#classPage)` * `[`AppendPage`](#classBook_1ade1695ea9d5e3caeb5f21ab0547afecf)`()` <a id="classBook_1ade1695ea9d5e3caeb5f21ab0547afecf"></a>

#### `public `[`Page`](#classPage)` * `[`AdvancePage`](#classBook_1a09558bd00066e4345d9bbec041e21f13)`()` <a id="classBook_1a09558bd00066e4345d9bbec041e21f13"></a>

#### `public `[`Page`](#classPage)` * `[`RetreatPage`](#classBook_1ae488851e0ae78d557da4bb32498c4dbd)`()` <a id="classBook_1ae488851e0ae78d557da4bb32498c4dbd"></a>

#### `public void `[`Cache`](#classBook_1a216549471bb1a3e9b0307273994f75a8)`()` <a id="classBook_1a216549471bb1a3e9b0307273994f75a8"></a>

#### `public void `[`Close`](#classBook_1a599499b98a5947d72348cb4d0fb2888b)`()` <a id="classBook_1a599499b98a5947d72348cb4d0fb2888b"></a>

#### `public u8 `[`Index`](#classBook_1a13f7cfec15d568c072fc74711c15fc22)`()` <a id="classBook_1a13f7cfec15d568c072fc74711c15fc22"></a>

#### `public void `[`IndexHTML`](#classBook_1a133fc1b34b390cec363730990d4b71df)`()` <a id="classBook_1a133fc1b34b390cec363730990d4b71df"></a>

#### `public u8 `[`Open`](#classBook_1a6af3adf1f2a9ae716ff31a7c3a344b1d)`()` <a id="classBook_1a6af3adf1f2a9ae716ff31a7c3a344b1d"></a>

#### `public u8 `[`Parse`](#classBook_1a0a4ccdfbf15b82980144da0df6cad262)`(bool fulltext)` <a id="classBook_1a0a4ccdfbf15b82980144da0df6cad262"></a>

#### `public int `[`ParseHTML`](#classBook_1a381ab60ba42c9a9a402fd41525e30a27)`()` <a id="classBook_1a381ab60ba42c9a9a402fd41525e30a27"></a>

#### `public void `[`Restore`](#classBook_1af5f6020e12953cf045500465d8c2b19e)`()` <a id="classBook_1af5f6020e12953cf045500465d8c2b19e"></a>

# class `Button` <a id="classButton"></a>

A very simple button with a text label.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Button`](#classButton_1a3b36df1ae23c58aedb9e15a713159459)`()` | 
`public  `[`Button`](#classButton_1ace5870e634d88fc0d70e05900778b61e)`(`[`Text`](#classText)` * typesetter)` | 
`public inline const char * `[`GetLabel`](#classButton_1a983f80f664eebefd8dd955bba8472966)`()` | 
`public void `[`Init`](#classButton_1a36506d8f8d8905a2a5157c07d3c5db99)`(`[`Text`](#classText)` * typesetter)` | 
`public void `[`Label`](#classButton_1a1ac6aa0e66981107ba4a52d6921fa4b5)`(const char * text)` | 
`public void `[`SetLabel`](#classButton_1a8a4939ad0dd823d7f685f34d4727a2e4)`(std::string & s)` | 
`public void `[`SetLabel2`](#classButton_1a6ef2957c0331c5c6ed771cd400ec6314)`(std::string s)` | label on next line, used for author in the library screen.
`public void `[`Draw`](#classButton_1a1114ef457f55fe860e0893a34c3a4000)`(u16 * fb,bool highlight)` | 
`public void `[`Move`](#classButton_1af42d4383e9c77bd11121877ab96accea)`(u16 x,u16 y)` | 
`public void `[`Resize`](#classButton_1a3b834052d2268ea041f582b6ec427387)`(u16 x,u16 y)` | 
`public bool `[`EnclosesPoint`](#classButton_1a4e9d1cd3a53a49aea062f2e08830f9bf)`(u16 x,u16 y)` | 

## Members

#### `public  `[`Button`](#classButton_1a3b36df1ae23c58aedb9e15a713159459)`()` <a id="classButton_1a3b36df1ae23c58aedb9e15a713159459"></a>

#### `public  `[`Button`](#classButton_1ace5870e634d88fc0d70e05900778b61e)`(`[`Text`](#classText)` * typesetter)` <a id="classButton_1ace5870e634d88fc0d70e05900778b61e"></a>

#### `public inline const char * `[`GetLabel`](#classButton_1a983f80f664eebefd8dd955bba8472966)`()` <a id="classButton_1a983f80f664eebefd8dd955bba8472966"></a>

#### `public void `[`Init`](#classButton_1a36506d8f8d8905a2a5157c07d3c5db99)`(`[`Text`](#classText)` * typesetter)` <a id="classButton_1a36506d8f8d8905a2a5157c07d3c5db99"></a>

#### `public void `[`Label`](#classButton_1a1ac6aa0e66981107ba4a52d6921fa4b5)`(const char * text)` <a id="classButton_1a1ac6aa0e66981107ba4a52d6921fa4b5"></a>

#### `public void `[`SetLabel`](#classButton_1a8a4939ad0dd823d7f685f34d4727a2e4)`(std::string & s)` <a id="classButton_1a8a4939ad0dd823d7f685f34d4727a2e4"></a>

#### `public void `[`SetLabel2`](#classButton_1a6ef2957c0331c5c6ed771cd400ec6314)`(std::string s)` <a id="classButton_1a6ef2957c0331c5c6ed771cd400ec6314"></a>

label on next line, used for author in the library screen.

#### `public void `[`Draw`](#classButton_1a1114ef457f55fe860e0893a34c3a4000)`(u16 * fb,bool highlight)` <a id="classButton_1a1114ef457f55fe860e0893a34c3a4000"></a>

#### `public void `[`Move`](#classButton_1af42d4383e9c77bd11121877ab96accea)`(u16 x,u16 y)` <a id="classButton_1af42d4383e9c77bd11121877ab96accea"></a>

#### `public void `[`Resize`](#classButton_1a3b834052d2268ea041f582b6ec427387)`(u16 x,u16 y)` <a id="classButton_1a3b834052d2268ea041f582b6ec427387"></a>

#### `public bool `[`EnclosesPoint`](#classButton_1a4e9d1cd3a53a49aea062f2e08830f9bf)`(u16 x,u16 y)` <a id="classButton_1a4e9d1cd3a53a49aea062f2e08830f9bf"></a>

# class `Cache` <a id="classCache"></a>

Homemade glyph cache.

Fetches from FreeType can be expensive, so keep advance and gylphs handy, keyed by UCS codepoint.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public map< u16, FT_GlyphSlot > `[`cacheMap`](#classCache_1ad3d78878923d8da5198ad991333d3c6d) | Associates each glyph cache index (value) with its Unicode code point (key).
`public u16 `[`cachenext`](#classCache_1a31398b66f5e4fec87e432e925d3f9b11) | ??
`public inline  `[`Cache`](#classCache_1a486f257a48e32d0083f8ae41f78074d1)`()` | 

## Members

#### `public map< u16, FT_GlyphSlot > `[`cacheMap`](#classCache_1ad3d78878923d8da5198ad991333d3c6d) <a id="classCache_1ad3d78878923d8da5198ad991333d3c6d"></a>

Associates each glyph cache index (value) with its Unicode code point (key).

#### `public u16 `[`cachenext`](#classCache_1a31398b66f5e4fec87e432e925d3f9b11) <a id="classCache_1a31398b66f5e4fec87e432e925d3f9b11"></a>

??

#### `public inline  `[`Cache`](#classCache_1a486f257a48e32d0083f8ae41f78074d1)`()` <a id="classCache_1a486f257a48e32d0083f8ae41f78074d1"></a>

# class `Page` <a id="classPage"></a>

A [Page](#classPage) stores the flowed output from the XML parse and is equipped to render a full left and right screen of text.

A [Book](#classBook) contains a vector of Pages.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public u8 * `[`buf`](#classPage_1a5186c0cc0a02de265ba8e2801214e9ee) | UTF-8 chars, allocated per-page at parse time, to exact length.
`public int `[`length`](#classPage_1af4439a4c65baef25f0fe739483ccaa2c) | Length of buf.
`public int `[`start`](#classPage_1a8befe9505e965afb83aa905a37988c2b) | In a book-long char buffer, where would i begin?
`public int `[`end`](#classPage_1ac356b14bf5a4d2c68c01d9d8c06f3015) | Ditto, for end char.
`public  `[`Page`](#classPage_1a7eae99cfc54194caf4036e1fe4a1100f)`(`[`Book`](#classBook)` * b)` | 
`public  `[`Page`](#classPage_1a7c60fa75008f10dea1fc31ab1a6294d4)`(`[`Book`](#classBook)` * b,`[`Text`](#classText)` * t)` | 
`public  `[`~Page`](#classPage_1a2341fff1cc032ab6528874175e7dd841)`()` | 
`public inline u8 * `[`GetBuffer`](#classPage_1aa2c9917d3cc0376de097898a97c610c6)`()` | 
`public inline int `[`GetLength`](#classPage_1aa7f188f5e48a3731e19b2c0e373a5d08)`()` | 
`public u8 `[`SetBuffer`](#classPage_1a5666a143b10486ea645866d41aea93b0)`(u8 * src,u16 len)` | Copy src to buf for len bytes.
`public void `[`Cache`](#classPage_1ad7cace82a1737a7e5be27c33671a8e4e)`(FILE * fp)` | 
`public void `[`Draw`](#classPage_1a120d47c28a473c6a40bb7b742e383f77)`(`[`Text`](#classText)` * ts)` | 

## Members

#### `public u8 * `[`buf`](#classPage_1a5186c0cc0a02de265ba8e2801214e9ee) <a id="classPage_1a5186c0cc0a02de265ba8e2801214e9ee"></a>

UTF-8 chars, allocated per-page at parse time, to exact length.

#### `public int `[`length`](#classPage_1af4439a4c65baef25f0fe739483ccaa2c) <a id="classPage_1af4439a4c65baef25f0fe739483ccaa2c"></a>

Length of buf.

#### `public int `[`start`](#classPage_1a8befe9505e965afb83aa905a37988c2b) <a id="classPage_1a8befe9505e965afb83aa905a37988c2b"></a>

In a book-long char buffer, where would i begin?

#### `public int `[`end`](#classPage_1ac356b14bf5a4d2c68c01d9d8c06f3015) <a id="classPage_1ac356b14bf5a4d2c68c01d9d8c06f3015"></a>

Ditto, for end char.

#### `public  `[`Page`](#classPage_1a7eae99cfc54194caf4036e1fe4a1100f)`(`[`Book`](#classBook)` * b)` <a id="classPage_1a7eae99cfc54194caf4036e1fe4a1100f"></a>

#### `public  `[`Page`](#classPage_1a7c60fa75008f10dea1fc31ab1a6294d4)`(`[`Book`](#classBook)` * b,`[`Text`](#classText)` * t)` <a id="classPage_1a7c60fa75008f10dea1fc31ab1a6294d4"></a>

#### `public  `[`~Page`](#classPage_1a2341fff1cc032ab6528874175e7dd841)`()` <a id="classPage_1a2341fff1cc032ab6528874175e7dd841"></a>

#### `public inline u8 * `[`GetBuffer`](#classPage_1aa2c9917d3cc0376de097898a97c610c6)`()` <a id="classPage_1aa2c9917d3cc0376de097898a97c610c6"></a>

#### `public inline int `[`GetLength`](#classPage_1aa7f188f5e48a3731e19b2c0e373a5d08)`()` <a id="classPage_1aa7f188f5e48a3731e19b2c0e373a5d08"></a>

#### `public u8 `[`SetBuffer`](#classPage_1a5666a143b10486ea645866d41aea93b0)`(u8 * src,u16 len)` <a id="classPage_1a5666a143b10486ea645866d41aea93b0"></a>

Copy src to buf for len bytes.

#### `public void `[`Cache`](#classPage_1ad7cace82a1737a7e5be27c33671a8e4e)`(FILE * fp)` <a id="classPage_1ad7cace82a1737a7e5be27c33671a8e4e"></a>

#### `public void `[`Draw`](#classPage_1a120d47c28a473c6a40bb7b742e383f77)`(`[`Text`](#classText)` * ts)` <a id="classPage_1a120d47c28a473c6a40bb7b742e383f77"></a>

# class `Prefs` <a id="classPrefs"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`App`](#classApp)` * `[`app`](#classPrefs_1a994be8b063636bdfa7e9ecde043998bb) | 
`public long `[`modtime`](#classPrefs_1a930a92be48a425e74bf303f4928edd75) | 
`public bool `[`swapshoulder`](#classPrefs_1a8f093327eb25a7fd907e1d788c8b6d03) | 
`public  `[`Prefs`](#classPrefs_1a5b03ef7f67aa1f16561814bbcd6f775f)`()` | 
`public  `[`Prefs`](#classPrefs_1a5345c304052d352f0f6f4988a1e0ae1d)`(`[`App`](#classApp)` * parent)` | 
`public  `[`~Prefs`](#classPrefs_1a39b6824f84cc55f5e8cbf1b790fe825a)`()` | 
`public int `[`Read`](#classPrefs_1a5a5749af5ce7245adf57fd3e20440c30)`()` | 
`public int `[`Write`](#classPrefs_1a6b3816ea3b818d1926fbd40479bedb02)`()` | 

## Members

#### `public `[`App`](#classApp)` * `[`app`](#classPrefs_1a994be8b063636bdfa7e9ecde043998bb) <a id="classPrefs_1a994be8b063636bdfa7e9ecde043998bb"></a>

#### `public long `[`modtime`](#classPrefs_1a930a92be48a425e74bf303f4928edd75) <a id="classPrefs_1a930a92be48a425e74bf303f4928edd75"></a>

#### `public bool `[`swapshoulder`](#classPrefs_1a8f093327eb25a7fd907e1d788c8b6d03) <a id="classPrefs_1a8f093327eb25a7fd907e1d788c8b6d03"></a>

#### `public  `[`Prefs`](#classPrefs_1a5b03ef7f67aa1f16561814bbcd6f775f)`()` <a id="classPrefs_1a5b03ef7f67aa1f16561814bbcd6f775f"></a>

#### `public  `[`Prefs`](#classPrefs_1a5345c304052d352f0f6f4988a1e0ae1d)`(`[`App`](#classApp)` * parent)` <a id="classPrefs_1a5345c304052d352f0f6f4988a1e0ae1d"></a>

#### `public  `[`~Prefs`](#classPrefs_1a39b6824f84cc55f5e8cbf1b790fe825a)`()` <a id="classPrefs_1a39b6824f84cc55f5e8cbf1b790fe825a"></a>

#### `public int `[`Read`](#classPrefs_1a5a5749af5ce7245adf57fd3e20440c30)`()` <a id="classPrefs_1a5a5749af5ce7245adf57fd3e20440c30"></a>

#### `public int `[`Write`](#classPrefs_1a6b3816ea3b818d1926fbd40479bedb02)`()` <a id="classPrefs_1a6b3816ea3b818d1926fbd40479bedb02"></a>

# class `Text` <a id="classText"></a>

Typesetter singleton that provides all text rendering services.

Implemented atop FreeType 2. Attempts to cache for draw performance using a homemade cache. The code using FreeType's cache is inoperative.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`App`](#classApp)` * `[`app`](#classText_1ab5bdfa0fec97bd60cd0c37d1934b389e) | 
`public int `[`pixelsize`](#classText_1ad8a292b53ae5019c6f933143a14c7198) | 
`public u8 `[`r`](#classText_1a91434dacb3c629b4d4992d14c04bdf05) | 
`public u8 `[`g`](#classText_1a7d02d9ed6da9e152e417b71650080bbf) | 
`public u8 `[`b`](#classText_1a6aaf3f2ab061378cab4f986192cd309d) | 
`public struct Text::@1 `[`bgcolor`](#classText_1ad4ba0c56e358124f0b8ad358b3238581) | Not used ... really.
`public bool `[`usebgcolor`](#classText_1a6a44b614a4f75e66ca35ae8381429d3a) | 
`public u16 * `[`screen`](#classText_1a62cac81ea0a890559727b55a9dc47821) | Pointers to screens and which one is current.
`public u16 * `[`screenleft`](#classText_1ad64b109213b87d24f6b925913d4f758a) | 
`public u16 * `[`screenright`](#classText_1a4f38f60da93d070eb62b038507db220d) | 
`public u16 * `[`offscreen`](#classText_1ab274f24f03919b60cdb7c8535ceedf8f) | Offscreen buffer. Only used when OFFSCREEN defined.
`public int `[`left`](#classText_1aa891f0dd9e3a59e33a7afa71089612d4) | 
`public int `[`right`](#classText_1a82907b53a19a28da0f2cc1dd8a0e9a6a) | 
`public int `[`top`](#classText_1a0fc80677f60f1217602dbaf245f45c89) | 
`public int `[`bottom`](#classText_1a7ece0e4981eead5f92d214160ccfcaa5) | 
`public struct Text::@2 `[`margin`](#classText_1ad2d89e63631c4dd2f1df38929a16cdef) | 
`public int `[`width`](#classText_1a430a4945727b044dcb471554b97dd4ee) | 
`public int `[`height`](#classText_1abff807af22e07cded3244104e845ec50) | 
`public struct Text::@3 `[`display`](#classText_1a93609aaa15be90df69c3cc105c484ac6) | 
`public int `[`linespacing`](#classText_1a1d620f12de889ba8992cb5bdcbc2e4e9) | 
`public bool `[`linebegan`](#classText_1ab42d2f7f48621d31b61b17e09345d1f8) | 
`public bool `[`bold`](#classText_1a1e057f962fb4288618a1fab6ec1af8e0) | 
`public bool `[`italic`](#classText_1ac3c9b6a2a191daf53e7f17b37deffd99) | 
`public int `[`stats_hits`](#classText_1a7950869a30ba92a2f7d38d05271b712b) | Total glyph cache hits.
`public int `[`stats_misses`](#classText_1a0814a21d5f4ba601030185182006706a) | Total glyph cache misses.
`public  `[`Text`](#classText_1ab3e26143fccc52699bcc5149cae852bc)`()` | 
`public inline  `[`Text`](#classText_1ad98b65c965f5ced99a3cd643a068a56a)`(class `[`App`](#classApp)` * parent)` | 
`public  `[`~Text`](#classText_1a2d49e5c280e205125b149f7777ae30c7)`()` | 
`public int `[`Init`](#classText_1a633cb58d81863ccb92eb9fc890b48208)`()` | 
`public void `[`InitPen`](#classText_1a037f17464fdab81f589ed1114d215043)`(void)` | 
`public void `[`Begin`](#classText_1a0098850cf84040bcda584c933523630d)`()` | 
`public void `[`End`](#classText_1a8cc4d6fea514b75e605ab9b4944f28da)`()` | 
`public u8 `[`GetAdvance`](#classText_1a58231ffe983b34e388e931e4d309615f)`(u32 ucs)` | 
`public u8 `[`GetAdvance`](#classText_1ad3c6488f4fb9ff705372eb2836c2a88b)`(u32 ucs,u8 style)` | 
`public u8 `[`GetCharCode`](#classText_1a2f4435c28b1fdace6401b0d1a78ca7f3)`(const char * txt,u32 * code)` | 
`public inline FT_Face `[`GetFace`](#classText_1af774143242cb61257415631606f9422a)`()` | 
`public inline FT_Face `[`GetFace`](#classText_1a6ea734c7aee80d720c0f681d3b019aa5)`(u8 style)` | 
`public string `[`GetFontFile`](#classText_1a0082191012a299ce6394a28f86a8fba1)`(u8 style)` | 
`public bool `[`GetFontName`](#classText_1ac4274834a3f80083902e4161ddb88fb5)`(std::string & s)` | 
`public u8 `[`GetHeight`](#classText_1ac1a5107444815addb4de6664a2f62b68)`(void)` | 
`public bool `[`GetInvert`](#classText_1a230733d383d191dd3d6a77b46c3b9f3c)`()` | 
`public void `[`GetPen`](#classText_1ab7ce2a23d3f88af0a942bb6684b32b14)`(u16 * x,u16 * y)` | 
`public void `[`GetPen`](#classText_1a2e0a1cd6dcb796ddeb0b19038cbf3ef9)`(u16 & x,u16 & y)` | 
`public u8 `[`GetPenX`](#classText_1a9de1e311748bac0e3305d5f6a61f086c)`()` | 
`public u8 `[`GetPenY`](#classText_1a0e62b0f5e8d1b8522a1c024c2e8da2b1)`()` | 
`public u8 `[`GetPixelSize`](#classText_1a921676ac63af0ce5021e556f5de00308)`()` | 
`public u16 * `[`GetScreen`](#classText_1adfd9fcce61dc032da23130fa0a7cbd3b)`()` | 
`public int `[`GetStringAdvance`](#classText_1a0e8414634e5fcaa148c6e92f2c515090)`(const char * txt)` | 
`public u8 `[`GetStringWidth`](#classText_1ab2c6d44aced69affd7dff15d01a56be0)`(const char * txt,u8 style)` | 
`public inline int `[`GetStyle`](#classText_1a80aca65d91054cc8c891f7827d43d9a6)`()` | 
`public void `[`SetInvert`](#classText_1a3827bc1fafd2e759c19d46b0cad3f4bf)`(bool invert)` | 
`public void `[`SetPen`](#classText_1a4e15ade71864266cd7bd4e4470a99dab)`(u16 x,u16 y)` | 
`public void `[`SetPixelSize`](#classText_1aa50b789dd2e687367735e81587b6f0d0)`(u8 size)` | 
`public bool `[`SetFace`](#classText_1a2c2321f348593579ed8147138747a1ba)`(u8 style)` | 
`public void `[`SetFontFile`](#classText_1a0a54786ab8cf99095332f2678864ccc7)`(const char * filename,u8 style)` | 
`public void `[`SetScreen`](#classText_1a28b13a5ca345e415b818cedd0905fa67)`(u16 * s)` | 
`public inline void `[`SetStyle`](#classText_1ab749d468f6800e2c56bad465855936f6)`(int astyle)` | 
`public void `[`ClearCache`](#classText_1aa959452435d04df93d3f70696db27892)`()` | 
`public void `[`ClearCache`](#classText_1abcf81e8b62e95e28854beb7562cc9d12)`(u8 style)` | 
`public void `[`ClearRect`](#classText_1acf7aefede773d79d701d1905ba7d86f7)`(u16 xl,u16 yl,u16 xh,u16 yh)` | 
`public void `[`ClearScreen`](#classText_1aae4bfe4ff189826ac2ad8fe25217adfc)`()` | 
`public void `[`ClearScreen`](#classText_1aa794fbe303760fb10168ce681709ac5b)`(u16 *,u8,u8,u8)` | 
`public void `[`CopyScreen`](#classText_1ade74d88578fe54b75213be5d89df5c79)`(u16 * src,u16 * dst)` | 
`public void `[`SwapScreens`](#classText_1aaa33036c3e92e4d4727f67fdb5e7babe)`()` | 
`public void `[`PrintChar`](#classText_1a2e55a7225cbc5050fc3bb335ae2be133)`(u32 ucs)` | 
`public void `[`PrintChar`](#classText_1a01fc352a0cfec89a042dcc1129135f52)`(u32 ucs,u8 style)` | 
`public bool `[`PrintNewLine`](#classText_1ad656b531b986a0e7dc297992ce7f4708)`(void)` | 
`public void `[`PrintStats`](#classText_1a29f76ab0a79c37a39bcb0c7e7572740e)`()` | 
`public void `[`PrintStatusMessage`](#classText_1ac37f759ebd48fc9288c916a632290bbd)`(const char * msg)` | 
`public void `[`PrintString`](#classText_1a4961c6035cecbf2eeb3150fd648a08f2)`(const char * string)` | 
`public void `[`PrintString`](#classText_1a54c89b61077b6967763bb1b2317925d9)`(const char * string,u8 style)` | 
`public void `[`PrintSplash`](#classText_1af9f81a861253fcb00deef3f7f4765ae0)`(u16 * screen)` | 

## Members

#### `public `[`App`](#classApp)` * `[`app`](#classText_1ab5bdfa0fec97bd60cd0c37d1934b389e) <a id="classText_1ab5bdfa0fec97bd60cd0c37d1934b389e"></a>

#### `public int `[`pixelsize`](#classText_1ad8a292b53ae5019c6f933143a14c7198) <a id="classText_1ad8a292b53ae5019c6f933143a14c7198"></a>

#### `public u8 `[`r`](#classText_1a91434dacb3c629b4d4992d14c04bdf05) <a id="classText_1a91434dacb3c629b4d4992d14c04bdf05"></a>

#### `public u8 `[`g`](#classText_1a7d02d9ed6da9e152e417b71650080bbf) <a id="classText_1a7d02d9ed6da9e152e417b71650080bbf"></a>

#### `public u8 `[`b`](#classText_1a6aaf3f2ab061378cab4f986192cd309d) <a id="classText_1a6aaf3f2ab061378cab4f986192cd309d"></a>

#### `public struct Text::@1 `[`bgcolor`](#classText_1ad4ba0c56e358124f0b8ad358b3238581) <a id="classText_1ad4ba0c56e358124f0b8ad358b3238581"></a>

Not used ... really.

#### `public bool `[`usebgcolor`](#classText_1a6a44b614a4f75e66ca35ae8381429d3a) <a id="classText_1a6a44b614a4f75e66ca35ae8381429d3a"></a>

#### `public u16 * `[`screen`](#classText_1a62cac81ea0a890559727b55a9dc47821) <a id="classText_1a62cac81ea0a890559727b55a9dc47821"></a>

Pointers to screens and which one is current.

#### `public u16 * `[`screenleft`](#classText_1ad64b109213b87d24f6b925913d4f758a) <a id="classText_1ad64b109213b87d24f6b925913d4f758a"></a>

#### `public u16 * `[`screenright`](#classText_1a4f38f60da93d070eb62b038507db220d) <a id="classText_1a4f38f60da93d070eb62b038507db220d"></a>

#### `public u16 * `[`offscreen`](#classText_1ab274f24f03919b60cdb7c8535ceedf8f) <a id="classText_1ab274f24f03919b60cdb7c8535ceedf8f"></a>

Offscreen buffer. Only used when OFFSCREEN defined.

#### `public int `[`left`](#classText_1aa891f0dd9e3a59e33a7afa71089612d4) <a id="classText_1aa891f0dd9e3a59e33a7afa71089612d4"></a>

#### `public int `[`right`](#classText_1a82907b53a19a28da0f2cc1dd8a0e9a6a) <a id="classText_1a82907b53a19a28da0f2cc1dd8a0e9a6a"></a>

#### `public int `[`top`](#classText_1a0fc80677f60f1217602dbaf245f45c89) <a id="classText_1a0fc80677f60f1217602dbaf245f45c89"></a>

#### `public int `[`bottom`](#classText_1a7ece0e4981eead5f92d214160ccfcaa5) <a id="classText_1a7ece0e4981eead5f92d214160ccfcaa5"></a>

#### `public struct Text::@2 `[`margin`](#classText_1ad2d89e63631c4dd2f1df38929a16cdef) <a id="classText_1ad2d89e63631c4dd2f1df38929a16cdef"></a>

#### `public int `[`width`](#classText_1a430a4945727b044dcb471554b97dd4ee) <a id="classText_1a430a4945727b044dcb471554b97dd4ee"></a>

#### `public int `[`height`](#classText_1abff807af22e07cded3244104e845ec50) <a id="classText_1abff807af22e07cded3244104e845ec50"></a>

#### `public struct Text::@3 `[`display`](#classText_1a93609aaa15be90df69c3cc105c484ac6) <a id="classText_1a93609aaa15be90df69c3cc105c484ac6"></a>

#### `public int `[`linespacing`](#classText_1a1d620f12de889ba8992cb5bdcbc2e4e9) <a id="classText_1a1d620f12de889ba8992cb5bdcbc2e4e9"></a>

#### `public bool `[`linebegan`](#classText_1ab42d2f7f48621d31b61b17e09345d1f8) <a id="classText_1ab42d2f7f48621d31b61b17e09345d1f8"></a>

#### `public bool `[`bold`](#classText_1a1e057f962fb4288618a1fab6ec1af8e0) <a id="classText_1a1e057f962fb4288618a1fab6ec1af8e0"></a>

#### `public bool `[`italic`](#classText_1ac3c9b6a2a191daf53e7f17b37deffd99) <a id="classText_1ac3c9b6a2a191daf53e7f17b37deffd99"></a>

#### `public int `[`stats_hits`](#classText_1a7950869a30ba92a2f7d38d05271b712b) <a id="classText_1a7950869a30ba92a2f7d38d05271b712b"></a>

Total glyph cache hits.

#### `public int `[`stats_misses`](#classText_1a0814a21d5f4ba601030185182006706a) <a id="classText_1a0814a21d5f4ba601030185182006706a"></a>

Total glyph cache misses.

#### `public  `[`Text`](#classText_1ab3e26143fccc52699bcc5149cae852bc)`()` <a id="classText_1ab3e26143fccc52699bcc5149cae852bc"></a>

#### `public inline  `[`Text`](#classText_1ad98b65c965f5ced99a3cd643a068a56a)`(class `[`App`](#classApp)` * parent)` <a id="classText_1ad98b65c965f5ced99a3cd643a068a56a"></a>

#### `public  `[`~Text`](#classText_1a2d49e5c280e205125b149f7777ae30c7)`()` <a id="classText_1a2d49e5c280e205125b149f7777ae30c7"></a>

#### `public int `[`Init`](#classText_1a633cb58d81863ccb92eb9fc890b48208)`()` <a id="classText_1a633cb58d81863ccb92eb9fc890b48208"></a>

#### `public void `[`InitPen`](#classText_1a037f17464fdab81f589ed1114d215043)`(void)` <a id="classText_1a037f17464fdab81f589ed1114d215043"></a>

#### `public void `[`Begin`](#classText_1a0098850cf84040bcda584c933523630d)`()` <a id="classText_1a0098850cf84040bcda584c933523630d"></a>

#### `public void `[`End`](#classText_1a8cc4d6fea514b75e605ab9b4944f28da)`()` <a id="classText_1a8cc4d6fea514b75e605ab9b4944f28da"></a>

#### `public u8 `[`GetAdvance`](#classText_1a58231ffe983b34e388e931e4d309615f)`(u32 ucs)` <a id="classText_1a58231ffe983b34e388e931e4d309615f"></a>

#### `public u8 `[`GetAdvance`](#classText_1ad3c6488f4fb9ff705372eb2836c2a88b)`(u32 ucs,u8 style)` <a id="classText_1ad3c6488f4fb9ff705372eb2836c2a88b"></a>

#### `public u8 `[`GetCharCode`](#classText_1a2f4435c28b1fdace6401b0d1a78ca7f3)`(const char * txt,u32 * code)` <a id="classText_1a2f4435c28b1fdace6401b0d1a78ca7f3"></a>

#### `public inline FT_Face `[`GetFace`](#classText_1af774143242cb61257415631606f9422a)`()` <a id="classText_1af774143242cb61257415631606f9422a"></a>

#### `public inline FT_Face `[`GetFace`](#classText_1a6ea734c7aee80d720c0f681d3b019aa5)`(u8 style)` <a id="classText_1a6ea734c7aee80d720c0f681d3b019aa5"></a>

#### `public string `[`GetFontFile`](#classText_1a0082191012a299ce6394a28f86a8fba1)`(u8 style)` <a id="classText_1a0082191012a299ce6394a28f86a8fba1"></a>

#### `public bool `[`GetFontName`](#classText_1ac4274834a3f80083902e4161ddb88fb5)`(std::string & s)` <a id="classText_1ac4274834a3f80083902e4161ddb88fb5"></a>

#### `public u8 `[`GetHeight`](#classText_1ac1a5107444815addb4de6664a2f62b68)`(void)` <a id="classText_1ac1a5107444815addb4de6664a2f62b68"></a>

#### `public bool `[`GetInvert`](#classText_1a230733d383d191dd3d6a77b46c3b9f3c)`()` <a id="classText_1a230733d383d191dd3d6a77b46c3b9f3c"></a>

#### `public void `[`GetPen`](#classText_1ab7ce2a23d3f88af0a942bb6684b32b14)`(u16 * x,u16 * y)` <a id="classText_1ab7ce2a23d3f88af0a942bb6684b32b14"></a>

#### `public void `[`GetPen`](#classText_1a2e0a1cd6dcb796ddeb0b19038cbf3ef9)`(u16 & x,u16 & y)` <a id="classText_1a2e0a1cd6dcb796ddeb0b19038cbf3ef9"></a>

#### `public u8 `[`GetPenX`](#classText_1a9de1e311748bac0e3305d5f6a61f086c)`()` <a id="classText_1a9de1e311748bac0e3305d5f6a61f086c"></a>

#### `public u8 `[`GetPenY`](#classText_1a0e62b0f5e8d1b8522a1c024c2e8da2b1)`()` <a id="classText_1a0e62b0f5e8d1b8522a1c024c2e8da2b1"></a>

#### `public u8 `[`GetPixelSize`](#classText_1a921676ac63af0ce5021e556f5de00308)`()` <a id="classText_1a921676ac63af0ce5021e556f5de00308"></a>

#### `public u16 * `[`GetScreen`](#classText_1adfd9fcce61dc032da23130fa0a7cbd3b)`()` <a id="classText_1adfd9fcce61dc032da23130fa0a7cbd3b"></a>

#### `public int `[`GetStringAdvance`](#classText_1a0e8414634e5fcaa148c6e92f2c515090)`(const char * txt)` <a id="classText_1a0e8414634e5fcaa148c6e92f2c515090"></a>

#### `public u8 `[`GetStringWidth`](#classText_1ab2c6d44aced69affd7dff15d01a56be0)`(const char * txt,u8 style)` <a id="classText_1ab2c6d44aced69affd7dff15d01a56be0"></a>

#### `public inline int `[`GetStyle`](#classText_1a80aca65d91054cc8c891f7827d43d9a6)`()` <a id="classText_1a80aca65d91054cc8c891f7827d43d9a6"></a>

#### `public void `[`SetInvert`](#classText_1a3827bc1fafd2e759c19d46b0cad3f4bf)`(bool invert)` <a id="classText_1a3827bc1fafd2e759c19d46b0cad3f4bf"></a>

#### `public void `[`SetPen`](#classText_1a4e15ade71864266cd7bd4e4470a99dab)`(u16 x,u16 y)` <a id="classText_1a4e15ade71864266cd7bd4e4470a99dab"></a>

#### `public void `[`SetPixelSize`](#classText_1aa50b789dd2e687367735e81587b6f0d0)`(u8 size)` <a id="classText_1aa50b789dd2e687367735e81587b6f0d0"></a>

#### `public bool `[`SetFace`](#classText_1a2c2321f348593579ed8147138747a1ba)`(u8 style)` <a id="classText_1a2c2321f348593579ed8147138747a1ba"></a>

#### `public void `[`SetFontFile`](#classText_1a0a54786ab8cf99095332f2678864ccc7)`(const char * filename,u8 style)` <a id="classText_1a0a54786ab8cf99095332f2678864ccc7"></a>

#### `public void `[`SetScreen`](#classText_1a28b13a5ca345e415b818cedd0905fa67)`(u16 * s)` <a id="classText_1a28b13a5ca345e415b818cedd0905fa67"></a>

#### `public inline void `[`SetStyle`](#classText_1ab749d468f6800e2c56bad465855936f6)`(int astyle)` <a id="classText_1ab749d468f6800e2c56bad465855936f6"></a>

#### `public void `[`ClearCache`](#classText_1aa959452435d04df93d3f70696db27892)`()` <a id="classText_1aa959452435d04df93d3f70696db27892"></a>

#### `public void `[`ClearCache`](#classText_1abcf81e8b62e95e28854beb7562cc9d12)`(u8 style)` <a id="classText_1abcf81e8b62e95e28854beb7562cc9d12"></a>

#### `public void `[`ClearRect`](#classText_1acf7aefede773d79d701d1905ba7d86f7)`(u16 xl,u16 yl,u16 xh,u16 yh)` <a id="classText_1acf7aefede773d79d701d1905ba7d86f7"></a>

#### `public void `[`ClearScreen`](#classText_1aae4bfe4ff189826ac2ad8fe25217adfc)`()` <a id="classText_1aae4bfe4ff189826ac2ad8fe25217adfc"></a>

#### `public void `[`ClearScreen`](#classText_1aa794fbe303760fb10168ce681709ac5b)`(u16 *,u8,u8,u8)` <a id="classText_1aa794fbe303760fb10168ce681709ac5b"></a>

#### `public void `[`CopyScreen`](#classText_1ade74d88578fe54b75213be5d89df5c79)`(u16 * src,u16 * dst)` <a id="classText_1ade74d88578fe54b75213be5d89df5c79"></a>

#### `public void `[`SwapScreens`](#classText_1aaa33036c3e92e4d4727f67fdb5e7babe)`()` <a id="classText_1aaa33036c3e92e4d4727f67fdb5e7babe"></a>

#### `public void `[`PrintChar`](#classText_1a2e55a7225cbc5050fc3bb335ae2be133)`(u32 ucs)` <a id="classText_1a2e55a7225cbc5050fc3bb335ae2be133"></a>

#### `public void `[`PrintChar`](#classText_1a01fc352a0cfec89a042dcc1129135f52)`(u32 ucs,u8 style)` <a id="classText_1a01fc352a0cfec89a042dcc1129135f52"></a>

#### `public bool `[`PrintNewLine`](#classText_1ad656b531b986a0e7dc297992ce7f4708)`(void)` <a id="classText_1ad656b531b986a0e7dc297992ce7f4708"></a>

#### `public void `[`PrintStats`](#classText_1a29f76ab0a79c37a39bcb0c7e7572740e)`()` <a id="classText_1a29f76ab0a79c37a39bcb0c7e7572740e"></a>

#### `public void `[`PrintStatusMessage`](#classText_1ac37f759ebd48fc9288c916a632290bbd)`(const char * msg)` <a id="classText_1ac37f759ebd48fc9288c916a632290bbd"></a>

#### `public void `[`PrintString`](#classText_1a4961c6035cecbf2eeb3150fd648a08f2)`(const char * string)` <a id="classText_1a4961c6035cecbf2eeb3150fd648a08f2"></a>

#### `public void `[`PrintString`](#classText_1a54c89b61077b6967763bb1b2317925d9)`(const char * string,u8 style)` <a id="classText_1a54c89b61077b6967763bb1b2317925d9"></a>

#### `public void `[`PrintSplash`](#classText_1af9f81a861253fcb00deef3f7f4765ae0)`(u16 * screen)` <a id="classText_1af9f81a861253fcb00deef3f7f4765ae0"></a>

# struct `button_t` <a id="structbutton__t"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`coord_t`](#structcoord__t)` `[`origin`](#structbutton__t_1a19d79bf8dbe6a4f8cb3941b73a7d8311) | 
`public `[`coord_t`](#structcoord__t)` `[`extent`](#structbutton__t_1af301b69a6cb37e2947c02331beafd0c0) | 
`public u8 `[`text`](#structbutton__t_1a10fab96deca692368b0c9f12d6bd519a) | 

## Members

#### `public `[`coord_t`](#structcoord__t)` `[`origin`](#structbutton__t_1a19d79bf8dbe6a4f8cb3941b73a7d8311) <a id="structbutton__t_1a19d79bf8dbe6a4f8cb3941b73a7d8311"></a>

#### `public `[`coord_t`](#structcoord__t)` `[`extent`](#structbutton__t_1af301b69a6cb37e2947c02331beafd0c0) <a id="structbutton__t_1af301b69a6cb37e2947c02331beafd0c0"></a>

#### `public u8 `[`text`](#structbutton__t_1a10fab96deca692368b0c9f12d6bd519a) <a id="structbutton__t_1a10fab96deca692368b0c9f12d6bd519a"></a>

# struct `coord_t` <a id="structcoord__t"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public u16 `[`x`](#structcoord__t_1a632cacff299442026175315d94121720) | 
`public u16 `[`y`](#structcoord__t_1a9cc55d483a9d8e5a5646fd2912f10217) | 

## Members

#### `public u16 `[`x`](#structcoord__t_1a632cacff299442026175315d94121720) <a id="structcoord__t_1a632cacff299442026175315d94121720"></a>

#### `public u16 `[`y`](#structcoord__t_1a9cc55d483a9d8e5a5646fd2912f10217) <a id="structcoord__t_1a9cc55d483a9d8e5a5646fd2912f10217"></a>

# struct `epub_data_t` <a id="structepub__data__t"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public epub_parse_t `[`type`](#structepub__data__t_1a3f82464d5749dfdd7bd4660bcf694476) | 
`public vector< std::string * > `[`ctx`](#structepub__data__t_1a5e75d15ac68fdb26186c7cf676cbdf93) | 
`public std::string `[`rootfile`](#structepub__data__t_1affb3440a062f80bad6b510d5cf0d4825) | 
`public std::vector< `[`epub_item`](#structepub__item)` * > `[`manifest`](#structepub__data__t_1a8028fd8710bd3709336354e32f1e37b6) | 
`public std::vector< `[`epub_itemref`](#structepub__itemref)` * > `[`spine`](#structepub__data__t_1a79cb28197f8d669446f224fed775da2d) | 
`public `[`Book`](#classBook)` * `[`book`](#structepub__data__t_1a21e60b8a5894dd5a250f42ef7379607a) | 
`public bool `[`metadataonly`](#structepub__data__t_1a0b91a665d5d21a140180177438055fc6) | 
`public std::string `[`title`](#structepub__data__t_1a361a7d7cbcc922baacbad463b1c7b128) | 
`public std::string `[`creator`](#structepub__data__t_1ae9660fdc4b45d888a4498364c44d5cc8) | 

## Members

#### `public epub_parse_t `[`type`](#structepub__data__t_1a3f82464d5749dfdd7bd4660bcf694476) <a id="structepub__data__t_1a3f82464d5749dfdd7bd4660bcf694476"></a>

#### `public vector< std::string * > `[`ctx`](#structepub__data__t_1a5e75d15ac68fdb26186c7cf676cbdf93) <a id="structepub__data__t_1a5e75d15ac68fdb26186c7cf676cbdf93"></a>

#### `public std::string `[`rootfile`](#structepub__data__t_1affb3440a062f80bad6b510d5cf0d4825) <a id="structepub__data__t_1affb3440a062f80bad6b510d5cf0d4825"></a>

#### `public std::vector< `[`epub_item`](#structepub__item)` * > `[`manifest`](#structepub__data__t_1a8028fd8710bd3709336354e32f1e37b6) <a id="structepub__data__t_1a8028fd8710bd3709336354e32f1e37b6"></a>

#### `public std::vector< `[`epub_itemref`](#structepub__itemref)` * > `[`spine`](#structepub__data__t_1a79cb28197f8d669446f224fed775da2d) <a id="structepub__data__t_1a79cb28197f8d669446f224fed775da2d"></a>

#### `public `[`Book`](#classBook)` * `[`book`](#structepub__data__t_1a21e60b8a5894dd5a250f42ef7379607a) <a id="structepub__data__t_1a21e60b8a5894dd5a250f42ef7379607a"></a>

#### `public bool `[`metadataonly`](#structepub__data__t_1a0b91a665d5d21a140180177438055fc6) <a id="structepub__data__t_1a0b91a665d5d21a140180177438055fc6"></a>

#### `public std::string `[`title`](#structepub__data__t_1a361a7d7cbcc922baacbad463b1c7b128) <a id="structepub__data__t_1a361a7d7cbcc922baacbad463b1c7b128"></a>

#### `public std::string `[`creator`](#structepub__data__t_1ae9660fdc4b45d888a4498364c44d5cc8) <a id="structepub__data__t_1ae9660fdc4b45d888a4498364c44d5cc8"></a>

# struct `epub_item` <a id="structepub__item"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`id`](#structepub__item_1a66b77667746bd2f68422cd65f4503f80) | 
`public std::string `[`href`](#structepub__item_1abe5baac29720373521769edcdb61f1ba) | 

## Members

#### `public std::string `[`id`](#structepub__item_1a66b77667746bd2f68422cd65f4503f80) <a id="structepub__item_1a66b77667746bd2f68422cd65f4503f80"></a>

#### `public std::string `[`href`](#structepub__item_1abe5baac29720373521769edcdb61f1ba) <a id="structepub__item_1abe5baac29720373521769edcdb61f1ba"></a>

# struct `epub_itemref` <a id="structepub__itemref"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`idref`](#structepub__itemref_1a3c467023528d0eddc542ff29e0054c00) | 

## Members

#### `public std::string `[`idref`](#structepub__itemref_1a3c467023528d0eddc542ff29e0054c00) <a id="structepub__itemref_1a3c467023528d0eddc542ff29e0054c00"></a>

# struct `FT_Freeables` <a id="structFT__Freeables"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public FT_Face `[`face`](#structFT__Freeables_1a2a87bcbef78b0cf294b38879bef62425) | 
`public FT_Library `[`library`](#structFT__Freeables_1a48a58561c9765a9b6d3258555f3fc12a) | 
`public FTC_Manager `[`manager`](#structFT__Freeables_1a04b596bdc33c6f79d5594e37446e83f5) | 

## Members

#### `public FT_Face `[`face`](#structFT__Freeables_1a2a87bcbef78b0cf294b38879bef62425) <a id="structFT__Freeables_1a2a87bcbef78b0cf294b38879bef62425"></a>

#### `public FT_Library `[`library`](#structFT__Freeables_1a48a58561c9765a9b6d3258555f3fc12a) <a id="structFT__Freeables_1a48a58561c9765a9b6d3258555f3fc12a"></a>

#### `public FTC_Manager `[`manager`](#structFT__Freeables_1a04b596bdc33c6f79d5594e37446e83f5) <a id="structFT__Freeables_1a04b596bdc33c6f79d5594e37446e83f5"></a>

# struct `parsedata_t` <a id="structparsedata__t"></a>

Expat parsing state.

This data structure is made available to all expat callbacks via (void*)data.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public context_t `[`stack`](#structparsedata__t_1a6c3b9236dba839cfc31605e463d17816) | 
`public u8 `[`stacksize`](#structparsedata__t_1a4390896e28ff3e34c073ef994291ccf4) | 
`public `[`Book`](#classBook)` * `[`book`](#structparsedata__t_1a8a35cf035df25828f1fddc0c96cacf77) | 
`public class `[`Prefs`](#classPrefs)` * `[`prefs`](#structparsedata__t_1aa2a2669b63d8066c0fc366339c3684e2) | 
`public int `[`screen`](#structparsedata__t_1a513d1d8132f00dfc4c2ad70bbdfc5fbd) | 
`public FT_Vector `[`pen`](#structparsedata__t_1aa50b3bfb5bdad579871a6eb85b8ebf78) | 
`public u8 `[`buf`](#structparsedata__t_1a5bb2951612aa951d10bf5fb5cc618053) | 
`public FILE * `[`cachefile`](#structparsedata__t_1a3c265087b7d62bff44f052617b150f95) | 
`public int `[`buflen`](#structparsedata__t_1aa098238c5a8cce75be94d2ad92d14487) | 
`public int `[`pos`](#structparsedata__t_1a4470c50e300231b5700c4bdaffb739d7) | Our total parse position in terms of cooked text.
`public bool `[`linebegan`](#structparsedata__t_1a5f5c64aaac3ca453a8f1fbe28e602061) | 
`public bool `[`bold`](#structparsedata__t_1a60ba1b677b4daa892da9b8f87f2630a5) | 
`public bool `[`italic`](#structparsedata__t_1a1452da31c841c4a05c0afa570318d24c) | 
`public int `[`status`](#structparsedata__t_1a491a8653b4e9b924c452866412c926b7) | 
`public int `[`totalbytes`](#structparsedata__t_1ace3954bce4e31e34c70f67ad00b61652) | 
`public int `[`pagecount`](#structparsedata__t_1a2a0830bfb74c5843aa6c6c2dda525596) | 

## Members

#### `public context_t `[`stack`](#structparsedata__t_1a6c3b9236dba839cfc31605e463d17816) <a id="structparsedata__t_1a6c3b9236dba839cfc31605e463d17816"></a>

#### `public u8 `[`stacksize`](#structparsedata__t_1a4390896e28ff3e34c073ef994291ccf4) <a id="structparsedata__t_1a4390896e28ff3e34c073ef994291ccf4"></a>

#### `public `[`Book`](#classBook)` * `[`book`](#structparsedata__t_1a8a35cf035df25828f1fddc0c96cacf77) <a id="structparsedata__t_1a8a35cf035df25828f1fddc0c96cacf77"></a>

#### `public class `[`Prefs`](#classPrefs)` * `[`prefs`](#structparsedata__t_1aa2a2669b63d8066c0fc366339c3684e2) <a id="structparsedata__t_1aa2a2669b63d8066c0fc366339c3684e2"></a>

#### `public int `[`screen`](#structparsedata__t_1a513d1d8132f00dfc4c2ad70bbdfc5fbd) <a id="structparsedata__t_1a513d1d8132f00dfc4c2ad70bbdfc5fbd"></a>

#### `public FT_Vector `[`pen`](#structparsedata__t_1aa50b3bfb5bdad579871a6eb85b8ebf78) <a id="structparsedata__t_1aa50b3bfb5bdad579871a6eb85b8ebf78"></a>

#### `public u8 `[`buf`](#structparsedata__t_1a5bb2951612aa951d10bf5fb5cc618053) <a id="structparsedata__t_1a5bb2951612aa951d10bf5fb5cc618053"></a>

#### `public FILE * `[`cachefile`](#structparsedata__t_1a3c265087b7d62bff44f052617b150f95) <a id="structparsedata__t_1a3c265087b7d62bff44f052617b150f95"></a>

#### `public int `[`buflen`](#structparsedata__t_1aa098238c5a8cce75be94d2ad92d14487) <a id="structparsedata__t_1aa098238c5a8cce75be94d2ad92d14487"></a>

#### `public int `[`pos`](#structparsedata__t_1a4470c50e300231b5700c4bdaffb739d7) <a id="structparsedata__t_1a4470c50e300231b5700c4bdaffb739d7"></a>

Our total parse position in terms of cooked text.

#### `public bool `[`linebegan`](#structparsedata__t_1a5f5c64aaac3ca453a8f1fbe28e602061) <a id="structparsedata__t_1a5f5c64aaac3ca453a8f1fbe28e602061"></a>

#### `public bool `[`bold`](#structparsedata__t_1a60ba1b677b4daa892da9b8f87f2630a5) <a id="structparsedata__t_1a60ba1b677b4daa892da9b8f87f2630a5"></a>

#### `public bool `[`italic`](#structparsedata__t_1a1452da31c841c4a05c0afa570318d24c) <a id="structparsedata__t_1a1452da31c841c4a05c0afa570318d24c"></a>

#### `public int `[`status`](#structparsedata__t_1a491a8653b4e9b924c452866412c926b7) <a id="structparsedata__t_1a491a8653b4e9b924c452866412c926b7"></a>

#### `public int `[`totalbytes`](#structparsedata__t_1ace3954bce4e31e34c70f67ad00b61652) <a id="structparsedata__t_1ace3954bce4e31e34c70f67ad00b61652"></a>

#### `public int `[`pagecount`](#structparsedata__t_1a2a0830bfb74c5843aa6c6c2dda525596) <a id="structparsedata__t_1a2a0830bfb74c5843aa6c6c2dda525596"></a>

# struct `TextCache_` <a id="structTextCache__"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public FTC_Manager `[`manager`](#structTextCache___1abb654d258cdfd5f2fb38646fef2424c0) | 
`public FTC_CMapCache `[`cmap`](#structTextCache___1a6303f8be08de562f2b11f51d55bedc81) | 
`public FTC_ImageCache `[`image`](#structTextCache___1a46330ff5d3d54977b6e158e161f17adf) | 
`public FTC_SBitCache `[`sbit`](#structTextCache___1a3ecabe468c28ecebe9a40c620ca1bbba) | 

## Members

#### `public FTC_Manager `[`manager`](#structTextCache___1abb654d258cdfd5f2fb38646fef2424c0) <a id="structTextCache___1abb654d258cdfd5f2fb38646fef2424c0"></a>

#### `public FTC_CMapCache `[`cmap`](#structTextCache___1a6303f8be08de562f2b11f51d55bedc81) <a id="structTextCache___1a6303f8be08de562f2b11f51d55bedc81"></a>

#### `public FTC_ImageCache `[`image`](#structTextCache___1a46330ff5d3d54977b6e158e161f17adf) <a id="structTextCache___1a46330ff5d3d54977b6e158e161f17adf"></a>

#### `public FTC_SBitCache `[`sbit`](#structTextCache___1a3ecabe468c28ecebe9a40c620ca1bbba) <a id="structTextCache___1a3ecabe468c28ecebe9a40c620ca1bbba"></a>

# struct `TextFaceRec_` <a id="structTextFaceRec__"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public char `[`file_path`](#structTextFaceRec___1a1dab0f6c8797ad4bd05b34f33b14151c) | 
`public int `[`face_index`](#structTextFaceRec___1a9cee79496451f2b36b9af9e7cf70fc00) | 

## Members

#### `public char `[`file_path`](#structTextFaceRec___1a1dab0f6c8797ad4bd05b34f33b14151c) <a id="structTextFaceRec___1a1dab0f6c8797ad4bd05b34f33b14151c"></a>

#### `public int `[`face_index`](#structTextFaceRec___1a9cee79496451f2b36b9af9e7cf70fc00) <a id="structTextFaceRec___1a9cee79496451f2b36b9af9e7cf70fc00"></a>

# struct `tm_unz_s` <a id="structtm__unz__s"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public uInt `[`tm_sec`](#structtm__unz__s_1ab91e69a9869e5db5be51b1aebaa5ea0d) | 
`public uInt `[`tm_min`](#structtm__unz__s_1ac5a6bf08a4c5db8ae2243d4f0c35b192) | 
`public uInt `[`tm_hour`](#structtm__unz__s_1ada09255f794d6c2db07ef73b77266b9c) | 
`public uInt `[`tm_mday`](#structtm__unz__s_1a51ed1873e1dcabf08ff0f85caf8aefee) | 
`public uInt `[`tm_mon`](#structtm__unz__s_1a4f5e461d8cad18d1aff7ec012168111d) | 
`public uInt `[`tm_year`](#structtm__unz__s_1a5f17147e3cfbbfdbeb2e29cbc1df8136) | 

## Members

#### `public uInt `[`tm_sec`](#structtm__unz__s_1ab91e69a9869e5db5be51b1aebaa5ea0d) <a id="structtm__unz__s_1ab91e69a9869e5db5be51b1aebaa5ea0d"></a>

#### `public uInt `[`tm_min`](#structtm__unz__s_1ac5a6bf08a4c5db8ae2243d4f0c35b192) <a id="structtm__unz__s_1ac5a6bf08a4c5db8ae2243d4f0c35b192"></a>

#### `public uInt `[`tm_hour`](#structtm__unz__s_1ada09255f794d6c2db07ef73b77266b9c) <a id="structtm__unz__s_1ada09255f794d6c2db07ef73b77266b9c"></a>

#### `public uInt `[`tm_mday`](#structtm__unz__s_1a51ed1873e1dcabf08ff0f85caf8aefee) <a id="structtm__unz__s_1a51ed1873e1dcabf08ff0f85caf8aefee"></a>

#### `public uInt `[`tm_mon`](#structtm__unz__s_1a4f5e461d8cad18d1aff7ec012168111d) <a id="structtm__unz__s_1a4f5e461d8cad18d1aff7ec012168111d"></a>

#### `public uInt `[`tm_year`](#structtm__unz__s_1a5f17147e3cfbbfdbeb2e29cbc1df8136) <a id="structtm__unz__s_1a5f17147e3cfbbfdbeb2e29cbc1df8136"></a>

# struct `unz_file_info_s` <a id="structunz__file__info__s"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public uLong `[`version`](#structunz__file__info__s_1a635f933b26b636d8314cef61af62fcef) | 
`public uLong `[`version_needed`](#structunz__file__info__s_1a1578aca2bb7fed658f9f94c78d00288e) | 
`public uLong `[`flag`](#structunz__file__info__s_1adff7171a3114d55e5532c593b1779ecc) | 
`public uLong `[`compression_method`](#structunz__file__info__s_1aaaca88f0ebec5c1cfebb436b8e70a774) | 
`public uLong `[`dosDate`](#structunz__file__info__s_1a14bd7da84cada0f4b1455d60274eef91) | 
`public uLong `[`crc`](#structunz__file__info__s_1a6d741cb2df07794d7a4794841148893b) | 
`public uLong `[`compressed_size`](#structunz__file__info__s_1a35ee9d733879c87565e40a545fe46fb6) | 
`public uLong `[`uncompressed_size`](#structunz__file__info__s_1a7696a98511bc57e389485e5313a9c2bf) | 
`public uLong `[`size_filename`](#structunz__file__info__s_1ae4f2f81a5301f7df9014838a56a496c6) | 
`public uLong `[`size_file_extra`](#structunz__file__info__s_1a479402dcb3555c922e3ce87c8f967990) | 
`public uLong `[`size_file_comment`](#structunz__file__info__s_1afa9feffb3b9c9c03e02599118d5f548e) | 
`public uLong `[`disk_num_start`](#structunz__file__info__s_1ab7bfba2b7d0cdb7260a7cd9f9ccd00ff) | 
`public uLong `[`internal_fa`](#structunz__file__info__s_1aa20738bf82bca71cc950b9475b5d8c3c) | 
`public uLong `[`external_fa`](#structunz__file__info__s_1ae3365fdb260668fca60bfb975b1513aa) | 
`public `[`tm_unz`](#structtm__unz__s)` `[`tmu_date`](#structunz__file__info__s_1ad52c08c65349f674b00244d81cdb1736) | 

## Members

#### `public uLong `[`version`](#structunz__file__info__s_1a635f933b26b636d8314cef61af62fcef) <a id="structunz__file__info__s_1a635f933b26b636d8314cef61af62fcef"></a>

#### `public uLong `[`version_needed`](#structunz__file__info__s_1a1578aca2bb7fed658f9f94c78d00288e) <a id="structunz__file__info__s_1a1578aca2bb7fed658f9f94c78d00288e"></a>

#### `public uLong `[`flag`](#structunz__file__info__s_1adff7171a3114d55e5532c593b1779ecc) <a id="structunz__file__info__s_1adff7171a3114d55e5532c593b1779ecc"></a>

#### `public uLong `[`compression_method`](#structunz__file__info__s_1aaaca88f0ebec5c1cfebb436b8e70a774) <a id="structunz__file__info__s_1aaaca88f0ebec5c1cfebb436b8e70a774"></a>

#### `public uLong `[`dosDate`](#structunz__file__info__s_1a14bd7da84cada0f4b1455d60274eef91) <a id="structunz__file__info__s_1a14bd7da84cada0f4b1455d60274eef91"></a>

#### `public uLong `[`crc`](#structunz__file__info__s_1a6d741cb2df07794d7a4794841148893b) <a id="structunz__file__info__s_1a6d741cb2df07794d7a4794841148893b"></a>

#### `public uLong `[`compressed_size`](#structunz__file__info__s_1a35ee9d733879c87565e40a545fe46fb6) <a id="structunz__file__info__s_1a35ee9d733879c87565e40a545fe46fb6"></a>

#### `public uLong `[`uncompressed_size`](#structunz__file__info__s_1a7696a98511bc57e389485e5313a9c2bf) <a id="structunz__file__info__s_1a7696a98511bc57e389485e5313a9c2bf"></a>

#### `public uLong `[`size_filename`](#structunz__file__info__s_1ae4f2f81a5301f7df9014838a56a496c6) <a id="structunz__file__info__s_1ae4f2f81a5301f7df9014838a56a496c6"></a>

#### `public uLong `[`size_file_extra`](#structunz__file__info__s_1a479402dcb3555c922e3ce87c8f967990) <a id="structunz__file__info__s_1a479402dcb3555c922e3ce87c8f967990"></a>

#### `public uLong `[`size_file_comment`](#structunz__file__info__s_1afa9feffb3b9c9c03e02599118d5f548e) <a id="structunz__file__info__s_1afa9feffb3b9c9c03e02599118d5f548e"></a>

#### `public uLong `[`disk_num_start`](#structunz__file__info__s_1ab7bfba2b7d0cdb7260a7cd9f9ccd00ff) <a id="structunz__file__info__s_1ab7bfba2b7d0cdb7260a7cd9f9ccd00ff"></a>

#### `public uLong `[`internal_fa`](#structunz__file__info__s_1aa20738bf82bca71cc950b9475b5d8c3c) <a id="structunz__file__info__s_1aa20738bf82bca71cc950b9475b5d8c3c"></a>

#### `public uLong `[`external_fa`](#structunz__file__info__s_1ae3365fdb260668fca60bfb975b1513aa) <a id="structunz__file__info__s_1ae3365fdb260668fca60bfb975b1513aa"></a>

#### `public `[`tm_unz`](#structtm__unz__s)` `[`tmu_date`](#structunz__file__info__s_1ad52c08c65349f674b00244d81cdb1736) <a id="structunz__file__info__s_1ad52c08c65349f674b00244d81cdb1736"></a>

# struct `unz_file_pos_s` <a id="structunz__file__pos__s"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public uLong `[`pos_in_zip_directory`](#structunz__file__pos__s_1a87d193346d3825363f899f574a2f3cb2) | 
`public uLong `[`num_of_file`](#structunz__file__pos__s_1a771dc0b7dba811b6174382f87f6800fc) | 

## Members

#### `public uLong `[`pos_in_zip_directory`](#structunz__file__pos__s_1a87d193346d3825363f899f574a2f3cb2) <a id="structunz__file__pos__s_1a87d193346d3825363f899f574a2f3cb2"></a>

#### `public uLong `[`num_of_file`](#structunz__file__pos__s_1a771dc0b7dba811b6174382f87f6800fc) <a id="structunz__file__pos__s_1a771dc0b7dba811b6174382f87f6800fc"></a>

# struct `unz_global_info_s` <a id="structunz__global__info__s"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public uLong `[`number_entry`](#structunz__global__info__s_1a827d1cd1d09f12acd6c2ee12494cb320) | 
`public uLong `[`size_comment`](#structunz__global__info__s_1a10b58ab57b62301de813ecac0e974363) | 

## Members

#### `public uLong `[`number_entry`](#structunz__global__info__s_1a827d1cd1d09f12acd6c2ee12494cb320) <a id="structunz__global__info__s_1a827d1cd1d09f12acd6c2ee12494cb320"></a>

#### `public uLong `[`size_comment`](#structunz__global__info__s_1a10b58ab57b62301de813ecac0e974363) <a id="structunz__global__info__s_1a10b58ab57b62301de813ecac0e974363"></a>

# struct `zlib_filefunc_def_s` <a id="structzlib__filefunc__def__s"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public open_file_func `[`zopen_file`](#structzlib__filefunc__def__s_1a49b78a559140e495b94af4d9dfe5c4e9) | 
`public read_file_func `[`zread_file`](#structzlib__filefunc__def__s_1ab14f748de7516525e5d2b78c47aca92e) | 
`public write_file_func `[`zwrite_file`](#structzlib__filefunc__def__s_1a710b490fec793486ef5bedd9f2e1136d) | 
`public tell_file_func `[`ztell_file`](#structzlib__filefunc__def__s_1ac8b933601443cdd83f8cc02004c77d0d) | 
`public seek_file_func `[`zseek_file`](#structzlib__filefunc__def__s_1a4747bdf97a3f44fe4b958114c11e1dcf) | 
`public close_file_func `[`zclose_file`](#structzlib__filefunc__def__s_1ac46ac7ec0540dce117dab3f210d26763) | 
`public testerror_file_func `[`zerror_file`](#structzlib__filefunc__def__s_1a61182b5b3ff83fb509b57ab4d2d9816d) | 
`public voidpf `[`opaque`](#structzlib__filefunc__def__s_1a494b6d634b61bdc7fc7caed8e4fbe3f4) | 

## Members

#### `public open_file_func `[`zopen_file`](#structzlib__filefunc__def__s_1a49b78a559140e495b94af4d9dfe5c4e9) <a id="structzlib__filefunc__def__s_1a49b78a559140e495b94af4d9dfe5c4e9"></a>

#### `public read_file_func `[`zread_file`](#structzlib__filefunc__def__s_1ab14f748de7516525e5d2b78c47aca92e) <a id="structzlib__filefunc__def__s_1ab14f748de7516525e5d2b78c47aca92e"></a>

#### `public write_file_func `[`zwrite_file`](#structzlib__filefunc__def__s_1a710b490fec793486ef5bedd9f2e1136d) <a id="structzlib__filefunc__def__s_1a710b490fec793486ef5bedd9f2e1136d"></a>

#### `public tell_file_func `[`ztell_file`](#structzlib__filefunc__def__s_1ac8b933601443cdd83f8cc02004c77d0d) <a id="structzlib__filefunc__def__s_1ac8b933601443cdd83f8cc02004c77d0d"></a>

#### `public seek_file_func `[`zseek_file`](#structzlib__filefunc__def__s_1a4747bdf97a3f44fe4b958114c11e1dcf) <a id="structzlib__filefunc__def__s_1a4747bdf97a3f44fe4b958114c11e1dcf"></a>

#### `public close_file_func `[`zclose_file`](#structzlib__filefunc__def__s_1ac46ac7ec0540dce117dab3f210d26763) <a id="structzlib__filefunc__def__s_1ac46ac7ec0540dce117dab3f210d26763"></a>

#### `public testerror_file_func `[`zerror_file`](#structzlib__filefunc__def__s_1a61182b5b3ff83fb509b57ab4d2d9816d) <a id="structzlib__filefunc__def__s_1a61182b5b3ff83fb509b57ab4d2d9816d"></a>

#### `public voidpf `[`opaque`](#structzlib__filefunc__def__s_1a494b6d634b61bdc7fc7caed8e4fbe3f4) <a id="structzlib__filefunc__def__s_1a494b6d634b61bdc7fc7caed8e4fbe3f4"></a>

Generated by [Moxygen](https://sourcey.com/moxygen)