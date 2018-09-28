# 搜索软件包

	$ yum search perl-CGI
	perl-CGI.noarch : Handle Common Gateway Interface requests and responses
	perl-CGI-Application.noarch : Framework for building reusable web-applications
	perl-CGI-Compile.noarch : Compile .cgi scripts to a code reference like ModPerl::Registry
	perl-CGI-Deurl-XS.x86_64 : Fast decoder for URL parameter strings
	perl-CGI-Emulate-PSGI.noarch : PSGI adapter for CGI applications
	perl-CGI-FastTemplate.noarch : Perl extension for managing templates and performing variable interpolation
	perl-CGI-FormBuilder.noarch : Easily generate and process stateful forms
	perl-CGI-Session.noarch : Persistent session data in CGI applications
	perl-CGI-SpeedyCGI.x86_64 : Speed up perl scripts by running them persistently

# 安装软件包

	$ sudo yum install perl-CGI

# 查看软件包相关的文件

	$ rpm -ql perl-CGI
	/usr/share/man/man3/CGI.3pm.gz
	/usr/share/man/man3/CGI::Apache.3pm.gz
	/usr/share/man/man3/CGI::Carp.3pm.gz
	/usr/share/man/man3/CGI::Cookie.3pm.gz

# 查询包的位置

	$ locate CGI.pm
	/usr/lib64/perl5/vendor_perl/FCGI.pm
	/usr/share/perl5/CGI.pm