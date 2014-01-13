知乎API分析
==========================
http://jokerblog.duapp.com/?cat=5
                                             
= 作为一个WindowsPhone并常刷知乎的用户，我一直期待知乎windowsphone版客户端的发布。可根据经验，WindowsPhone这种小众群体一般很难获得关注，其应用的缺乏简直令人心酸。所谓求人不如求自己，于是我打算分析知乎的API，自己写一个WindowsPhone版的客户端。

我借了我朋友潇湘竹的iphone5，在电脑的fiddler中抓取知乎的数据包（使用fiddler抓取iphone的包的方法在网上可以找的到，这里就不详述了）。

首先是知乎登陆的API，在fiddler中可看出其post的地址是https://oauth.zhihu.com/token，其Request Headers如下（使用c#编写，）：
-public static HttpAssistant.Header requestHeader = new HttpAssistant.Header();
            -requestHeader.Method = HttpAssistant.HttpRequestMethods.Post;
            -requestHeader.AcceptEncoding = "gzip, deflate";
            -requestHeader.Accept = "application/json";
            -requestHeader.Connection = "Keep-Alive";
            -requestHeader.UserAgent = "ZhihuAppIrisRelease/96 (iPhone; iOS 6.1.2; Scale/2.00)";
            -requestHeader.ContentType = "application/x-www-form-urlencoded; charset=utf-8";
            -requestHeader.Authorization = authBasic;
            -requestHeader.XAPIVERSION = "3.0";
            -requestHeader.XAPPVERSION = "2.1.0";
其返回值为一个json类型的数据：

?
1
{"token_type":"bearer","access_token":"fc25004cfe424c83bec4e0189428b345","expires_in":2592000,"refresh_token":"6595ad8bcd9a489a965f2282bf54a04f"}
其post值为：

?
1
client_id=4bc899f2695f417eb733f3d21a7be0&client_key=d179a1e11f2347a48c7f928d354621&email=panshichen_joker%40outlook.com&grant_type=password&password=111111
经过删除并重装客户端及换账号登陆等操作，可知以下数据始终不变：

?
1
2
3
4
private string clientId = "4bc899f2695f417eb733f3d21a7be0";
        private string clientKey = "d179a1e11f2347a48c7f928d354621";
        private string authBasic = "Basic NGJjODk5ZjI2OTVmNDE3ZWI3MzNmM2QyMWE3YmUwOmQxNzlhMWUxMWYyMzQ3YTQ4YzdmOTI4ZDM1NDYyMQ==";
        private string authBearer = "Bearer ";
且：

?
1
authBearer += accessToken;
按上述数据提交，发现登陆成功！

这着的知乎api就没什么内容了，以下是知乎的各个api，其post地址为：

?
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
/// <summary>
        /// 登录
        /// </summary>
        public static string Login { get { return "https://oauth.zhihu.com/token"; } }
        /// <summary>
        /// 个人资料
        /// </summary>
        public static string PeopleSelf { get { return "https://api.zhihu.com/people/self"; } }
        /// <summary>
        /// 未读消息数量
        /// </summary>
        public static string UnreadCount { get { return "https://api.zhihu.com/unread_count"; } }
        /// <summary>
        /// 最新动态
        /// </summary>
        public static string Feeds { get { return "https://api.zhihu.com/feeds"; } }
        /// <summary>
        /// 热门问答
        /// </summary>
        public static string ExploreAnswers { get { return "https://api.zhihu.com/explore/answers"; } }
        /// <summary>
        /// 热门收藏
        /// </summary>
        public static string ExploreCollections { get { return "https://api.zhihu.com/explore/collections"; } }
        /// <summary>
        /// 随便看看
        /// </summary>
        public static string ExploreRandom { get { return "https://api.zhihu.com/explore/random_question"; } }
        /// <summary>
        /// 消息内容
        /// </summary>
        public static string NotificationContent { get { return "https://api.zhihu.com/notifications/content"; } }
        /// <summary>
        /// 与我相关
        /// </summary>
        public static string NotificationLove { get { return "https://api.zhihu.com/notifications/love"; } }
        /// <summary>
        /// 私信
        /// </summary>
        public static string Inbox { get { return "https://api.zhihu.com/inbox"; } }
其提交函数为：

?
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
public dynamic feeds()
       {
           try
           {
               requestHeader.Method = HttpAssistant.HttpRequestMethods.Get;
               requestHeader.Authorization = authBearer;
               requestBody.Data = "";
               string ret = requestProcess.StringResponse(ZhihuApi.Feeds, requestHeader, requestBody, System.Text.Encoding.UTF8);
               return Json.JsonDecode(ret);
 
           }
           catch (Exception)
           {
 
               return null;
           }
 
       }
余者皆同。