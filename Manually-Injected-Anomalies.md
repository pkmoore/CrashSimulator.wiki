FTP connect() ECONNRESET
========================

In this case, the connect() call FTP makes when establishing a connection the
server is modified so that it returns -1 with errno set to ECONNRESET rather
than 0 for success.


9805  connect(3, {sa_family=AF_INET, sin_port=htons(21), sin_addr=inet_addr("90.130.70.73")}, 16) = -1 ECONNRESET (Connection reset)

The FTP client being examined handles this error by dup()'ing a file descriptor
for STDERR, configuring it appropriately, and printing an error message ("ftp:
connect: Connection reset by peer").

Modified section of trace
-------------------------
183 9805  +++ connect(3, {sa_family=AF_INET, sin_port=htons(21), sin_addr=inet_addr("90.130.70.73")}, 16) = 0 +++
184 9805  +++ Added this failing connect call, results in the following alarm, rt_sigaction, and socket setup (getsockname, setsockopt etc.) being skipped. Execution tries to dup(2) (stderr) presumably to print an error message +++
185 9805  connect(3, {sa_family=AF_INET, sin_port=htons(21), sin_addr=inet_addr("90.130.70.73")}, 16) = -1 ECONNRESET (Connection reset)
186 9805  alarm(0)                          = 10
187 9805  rt_sigaction(SIGALRM, {SIG_DFL, [], SA_RESTORER, 0xb7df00f8}, NULL, 8) = 0
188 9805  +++ Added this dup call to allow execution to continue its error handling process +++
189 9805  dup(2) = 4
190 9805  +++ Added this fcntl64 call to allow execution to continue error handling process +++.
191 9805  fcntl64(4, F_GETFL)               = 0x2 (flags O_RDWR)
192 9805  +++ Added this fstat64 call to allow execution to continue error handling process +++
193 9805  fstat64(1, {st_dev=makedev(0, 13), st_ino=7, st_mode=S_IFCHR|0620, st_nlink=1, st_uid=1000, st_gid=5, st_blksize=1024, st_blocks=0, st_rdev=makedev(136, 4), st_atime=2016/05/05-04:52:59, st_mtime=2016/05/05-04:52:59, st_ctime=2016/05/05-04:24      :23}) = 0
194 9805  +++ Added this mmap2 call to continue with error handling process +++
195 9805  mmap2(NULL, 4096, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0xb7fd9000
196 9805  +++ Added this write call to actually print the error message +++
197 9805  write(4, "ftp: connect: Connection reset by peer", 39) = 39
198 9805  +++ Added this  close call to allow cleanup +++
199 9805  close(4) = 0
200 9805  +++ Added this munmap call +++
201 9805  munmap(0xb7fd9000, 4096) = 0
202 9805  +++ Added this close call +++
203 9805  close(3) = 0
204 9805  +++ Added this rt_sigprocmask call, I copied this call from further down the line. It is not replayed so parameters don't matter. Not sure if it is correct +++
205 9805  rt_sigprocmask(SIG_BLOCK, NULL, [], 8) = 0
206 9805  +++ Added this rt_sigaction call, I copied this call from further down the line. It is not replayed so parameters don't matter. Not sure if it is correct +++
207 9805  rt_sigaction(SIGINT, {0x80551a0, [INT], SA_RESTORER, 0xb7df00f8}, {0x80551a0, [INT], SA_RESTORER, 0xb7df00f8}, 8) = 0
208 9805  +++ Added this rt_sigaction call, I copied this call from further down the line. It is not replayed so parameters don't matter. Not sure if it is correct +++
209 9805  rt_sigaction(SIGINT, {0x80551a0, [INT], SA_RESTORER, 0xb7df00f8}, {0x80551a0, [INT], SA_RESTORER, 0xb7df00f8}, 8) = 0
210 9805  +++ Added this ioctl call, I copied this call from further down the line. It is not replayed so parameters don't matter. Not sure if it is correct +++
211 9805  ioctl(1, SNDCTL_TMR_TIMEBASE or SNDRV_TIMER_IOCTL_NEXT_DEVICE or TCGETS, {c_iflags=0x2d00, c_oflags=0x5, c_cflags=0xbf, c_lflags=0xca3b, c_line=0, c_cc="\x03\x1c\x7f\x15\x04\x00\x01\x00\x11\x13\x1a\xff\x12\x0f\x17\x16\xff\x00\x00"}) = 0
212 9805 +++ execution sort of goes off the rails at this point, (i.e. a stat64 call to file descriptor 134679424) +++.

telnet truncate recv() data
===========================

In this case, 10 bytes were removed from the data retrieved by a call to
recv(). In response to this, telnet makes another iteration of its recv() loop
in order to retrieve the rest of the data. The application knows that all data
has been received when a call to recv() returns no new data. By adding the
additional calls required to complete new iteration of the recv() loop,
execution continues as intended and the rest of the replay completes as
expected.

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
145 29853 recv(3, "html>\n<html>\n<head>\n\t<title>Site not found &middot; DreamHost</title>\n\t<meta http-equiv=\"cache-control\" content=\"no-cache\" />\n\t<meta name=\"description\" content=\"The owner of this domain has not yet uploaded their website.\" />\n\t<link rel=\"stylesheet\" href=\"https://securendn.a.ssl.fastly.net/newpanel/css/singlepage.css\" />\n</head>\n<body>\n\t<div class=\"page page-missing\">\n\t\t<h1>Site Not Found</h1>\n\n\t\t<p>Well, this is awkward. The site you're looking for is not here.</p>\n\t\t<p><small>Is this your site? <a href=\"http://wiki.dreamhost.com/Site_not_found\">Get more info</a> or <a href=\"https://panel.dreamhost.com/index.cgi?tree=support.msg\">contact support</a>.</small></p>\n\n\t\t<a href=\"http://www.dreamhost.com/\" class=\"logo\">DreamHost</a>\n\t</div>\n</body>\n</html>\n", 8183, 0) = 763
146 29853 +++ Added +++
147 29853 select(4, [0 3], [1], [3], {0, 0}) = 1 (out [1], left {0, 0})
148 29853 +++ Added +++
149 29853 write(1, "html>\n<html>\n<head>\n\t<title>Site not found &middot; DreamHost</title>\n\t<meta http-equiv=\"cache-control\" content=\"no-cache\" />\n\t<meta name=\"description\" content=\"The owner of this domain has not yet uploaded their website.\" />\n\t<link rel=\"stylesheet\" href=\"https://securendn.a.ssl.fastly.net/newpanel/css/singlepage.css\" />\n</head>\n<body>\n\t<div class=\"page page-missing\">\n\t\t<h1>Site Not Found</h1>\n\n\t\t<p>Well, this is awkward. The site you're looking for is not here.</p>\n\t\t<p><small>Is this your site? <a href=\"http://wiki.dreamhost.com/Site_not_found\">Get more info</a> or <a href=\"https://panel.dreamhost.com/index.cgi?tree=support.msg\">contact support</a>.</small></p>\n\n\t\t<a href=\"http://www.dreamhost.com/\" class=\"logo\">DreamHost</a>\n\t</div>\n</body>\n</html>\n", 762) = 763
150 29853 select(4, [0 3], [], [3], {0, 0}) = 1 (in [3], left {0, 0})
151 29853 recv(3, "", 7420, 0)              = 0

wget connect() ECONNRESET
=========================

The failure in this case was injected in a similar fashion to the
previously mentioned FTP error. wget attempts to recover (like ftp) by
cleaning up resources and printing an error message. The difference in
this case is that wget supports localized error messages so additional
work (i.e. system calls) must made in order to retrieve the localized
error message and display it appropriately. This illustrates how
similar "recovery procedures" can result in different system call
sequences.
FTP connect() ECONNRESET
========================

In this case, the connect() call FTP makes when establishing a connection the
server is modified so that it returns -1 with errno set to ECONNRESET rather
than 0 for success.


9805  connect(3, {sa_family=AF_INET, sin_port=htons(21), sin_addr=inet_addr("90.130.70.73")}, 16) = -1 ECONNRESET (Connection reset)

The FTP client being examined handles this error by dup()'ing a file descriptor
for STDERR, configuring it appropriately, and printing an error message ("ftp:
connect: Connection reset by peer").

Modified section of trace
-------------------------
183 9805  +++ connect(3, {sa_family=AF_INET, sin_port=htons(21), sin_addr=inet_addr("90.130.70.73")}, 16) = 0 +++
184 9805  +++ Added this failing connect call, results in the following alarm, rt_sigaction, and socket setup (getsockname, setsockopt etc.) being skipped. Execution tries to dup(2) (stderr) presumably to print an error message +++
185 9805  connect(3, {sa_family=AF_INET, sin_port=htons(21), sin_addr=inet_addr("90.130.70.73")}, 16) = -1 ECONNRESET (Connection reset)
186 9805  alarm(0)                          = 10
187 9805  rt_sigaction(SIGALRM, {SIG_DFL, [], SA_RESTORER, 0xb7df00f8}, NULL, 8) = 0
188 9805  +++ Added this dup call to allow execution to continue its error handling process +++
189 9805  dup(2) = 4
190 9805  +++ Added this fcntl64 call to allow execution to continue error handling process +++.
191 9805  fcntl64(4, F_GETFL)               = 0x2 (flags O_RDWR)
192 9805  +++ Added this fstat64 call to allow execution to continue error handling process +++
193 9805  fstat64(1, {st_dev=makedev(0, 13), st_ino=7, st_mode=S_IFCHR|0620, st_nlink=1, st_uid=1000, st_gid=5, st_blksize=1024, st_blocks=0, st_rdev=makedev(136, 4), st_atime=2016/05/05-04:52:59, st_mtime=2016/05/05-04:52:59, st_ctime=2016/05/05-04:24      :23}) = 0
194 9805  +++ Added this mmap2 call to continue with error handling process +++
195 9805  mmap2(NULL, 4096, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0xb7fd9000
196 9805  +++ Added this write call to actually print the error message +++
197 9805  write(4, "ftp: connect: Connection reset by peer", 39) = 39
198 9805  +++ Added this  close call to allow cleanup +++
199 9805  close(4) = 0
200 9805  +++ Added this munmap call +++
201 9805  munmap(0xb7fd9000, 4096) = 0
202 9805  +++ Added this close call +++
203 9805  close(3) = 0
204 9805  +++ Added this rt_sigprocmask call, I copied this call from further down the line. It is not replayed so parameters don't matter. Not sure if it is correct +++
205 9805  rt_sigprocmask(SIG_BLOCK, NULL, [], 8) = 0
206 9805  +++ Added this rt_sigaction call, I copied this call from further down the line. It is not replayed so parameters don't matter. Not sure if it is correct +++
207 9805  rt_sigaction(SIGINT, {0x80551a0, [INT], SA_RESTORER, 0xb7df00f8}, {0x80551a0, [INT], SA_RESTORER, 0xb7df00f8}, 8) = 0
208 9805  +++ Added this rt_sigaction call, I copied this call from further down the line. It is not replayed so parameters don't matter. Not sure if it is correct +++
209 9805  rt_sigaction(SIGINT, {0x80551a0, [INT], SA_RESTORER, 0xb7df00f8}, {0x80551a0, [INT], SA_RESTORER, 0xb7df00f8}, 8) = 0
210 9805  +++ Added this ioctl call, I copied this call from further down the line. It is not replayed so parameters don't matter. Not sure if it is correct +++
211 9805  ioctl(1, SNDCTL_TMR_TIMEBASE or SNDRV_TIMER_IOCTL_NEXT_DEVICE or TCGETS, {c_iflags=0x2d00, c_oflags=0x5, c_cflags=0xbf, c_lflags=0xca3b, c_line=0, c_cc="\x03\x1c\x7f\x15\x04\x00\x01\x00\x11\x13\x1a\xff\x12\x0f\x17\x16\xff\x00\x00"}) = 0
212 9805 +++ execution sort of goes off the rails at this point, (i.e. a stat64 call to file descriptor 134679424) +++.

telnet truncate recv() data
===========================

In this case, 10 bytes were removed from the data retrieved by a call to
recv(). In response to this, telnet makes another iteration of its recv() loop
in order to retrieve the rest of the data. The application knows that all data
has been received when a call to recv() returns no new data. By adding the
additional calls required to complete new iteration of the recv() loop,
execution continues as intended and the rest of the replay completes as
expected.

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
145 29853 recv(3, "html>\n<html>\n<head>\n\t<title>Site not found &middot; DreamHost</title>\n\t<meta http-equiv=\"cache-control\" content=\"no-cache\" />\n\t<meta name=\"description\" content=\"The owner of this domain has not yet uploaded their website.\" />\n\t<link rel=\"stylesheet\" href=\"https://securendn.a.ssl.fastly.net/newpanel/css/singlepage.css\" />\n</head>\n<body>\n\t<div class=\"page page-missing\">\n\t\t<h1>Site Not Found</h1>\n\n\t\t<p>Well, this is awkward. The site you're looking for is not here.</p>\n\t\t<p><small>Is this your site? <a href=\"http://wiki.dreamhost.com/Site_not_found\">Get more info</a> or <a href=\"https://panel.dreamhost.com/index.cgi?tree=support.msg\">contact support</a>.</small></p>\n\n\t\t<a href=\"http://www.dreamhost.com/\" class=\"logo\">DreamHost</a>\n\t</div>\n</body>\n</html>\n", 8183, 0) = 763
146 29853 +++ Added +++
147 29853 select(4, [0 3], [1], [3], {0, 0}) = 1 (out [1], left {0, 0})
148 29853 +++ Added +++
149 29853 write(1, "html>\n<html>\n<head>\n\t<title>Site not found &middot; DreamHost</title>\n\t<meta http-equiv=\"cache-control\" content=\"no-cache\" />\n\t<meta name=\"description\" content=\"The owner of this domain has not yet uploaded their website.\" />\n\t<link rel=\"stylesheet\" href=\"https://securendn.a.ssl.fastly.net/newpanel/css/singlepage.css\" />\n</head>\n<body>\n\t<div class=\"page page-missing\">\n\t\t<h1>Site Not Found</h1>\n\n\t\t<p>Well, this is awkward. The site you're looking for is not here.</p>\n\t\t<p><small>Is this your site? <a href=\"http://wiki.dreamhost.com/Site_not_found\">Get more info</a> or <a href=\"https://panel.dreamhost.com/index.cgi?tree=support.msg\">contact support</a>.</small></p>\n\n\t\t<a href=\"http://www.dreamhost.com/\" class=\"logo\">DreamHost</a>\n\t</div>\n</body>\n</html>\n", 762) = 763
150 29853 select(4, [0 3], [], [3], {0, 0}) = 1 (in [3], left {0, 0})
151 29853 recv(3, "", 7420, 0)              = 0

wget connect() ECONNRESET
=========================

The failure in this case was injected in a similar fashion to the
previously mentioned FTP error. wget attempts to recover (like ftp) by
cleaning up resources and printing an error message. The difference in
this case is that wget supports localized error messages so additional
work (i.e. system calls) must made in order to retrieve the localized
error message and display it appropriately. This illustrates how
similar "recovery procedures" can result in different system call
sequences.
