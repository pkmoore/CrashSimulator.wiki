134 29853 +++ In this trace (as compared to the "unmodified" version) I manually subtracted 10 bytes off the first receive and added the marked calls to+++
  135 29853 +++ allow the execution to continue. The results of replay are the same as the unmodified replay, just accomplished with more iterations of telnet's recv() loop+++
  136 29853 +++ Added +++
  137 29853 recv(3, "<!doctype", 8191, 0) = 9
  138 29853 +++ Added +++
  139 29853 select(4, [0 3], [1], [3], {0, 0}) = 1 (out [1], left {0, 0})
  140 29853 +++ Added +++
  141 29853 write(1, "<!doctype", 9) = 9
  142 29853 +++ Added +++
  143 29853 select(4, [0 3], [], [3], NULL)   = 1 (in [3])
  144 29853 +++ Added +++
  145 29853 recv(3, "html>\n<html>\n<head>\n\t<title>Site not found &middot; DreamHost</title>\n\t<meta http-equiv=\"cache-control\" content=\"no-cache\" />\n\t<meta name=\"description\" content=\"The owner of this domain has not yet uploaded their websi      te.\" />\n\t<link rel=\"stylesheet\" href=\"https://securendn.a.ssl.fastly.net/newpanel/css/singlepage.css\" />\n</head>\n<body>\n\t<div class=\"page page-missing\">\n\t\t<h1>Site Not Found</h1>\n\n\t\t<p>Well, this is awkward. The site you're look      ing for is not here.</p>\n\t\t<p><small>Is this your site? <a href=\"http://wiki.dreamhost.com/Site_not_found\">Get more info</a> or <a href=\"https://panel.dreamhost.com/index.cgi?tree=support.msg\">contact support</a>.</small></p>\n\n\t\t<a href=      \"http://www.dreamhost.com/\" class=\"logo\">DreamHost</a>\n\t</div>\n</body>\n</html>\n", 8183, 0) = 763
  146 29853 +++ Added +++
  147 29853 select(4, [0 3], [1], [3], {0, 0}) = 1 (out [1], left {0, 0})
  148 29853 +++ Added +++
  149 29853 write(1, "html>\n<html>\n<head>\n\t<title>Site not found &middot; DreamHost</title>\n\t<meta http-equiv=\"cache-control\" content=\"no-cache\" />\n\t<meta name=\"description\" content=\"The owner of this domain has not yet uploaded their webs      ite.\" />\n\t<link rel=\"stylesheet\" href=\"https://securendn.a.ssl.fastly.net/newpanel/css/singlepage.css\" />\n</head>\n<body>\n\t<div class=\"page page-missing\">\n\t\t<h1>Site Not Found</h1>\n\n\t\t<p>Well, this is awkward. The site you're loo      king for is not here.</p>\n\t\t<p><small>Is this your site? <a href=\"http://wiki.dreamhost.com/Site_not_found\">Get more info</a> or <a href=\"https://panel.dreamhost.com/index.cgi?tree=support.msg\">contact support</a>.</small></p>\n\n\t\t<a href      =\"http://www.dreamhost.com/\" class=\"logo\">DreamHost</a>\n\t</div>\n</body>\n</html>\n", 762) = 763
  150 29853 select(4, [0 3], [], [3], {0, 0}) = 1 (in [3], left {0, 0})
  151 29853 recv(3, "", 7420, 0)              = 0