
    brew install couchdb
    ==> Downloading https://github.com/apache/couchdb/tarball/1.1.0
    File already downloaded in /Users/marc/Library/Caches/Homebrew
    ==> ./bootstrap
    ==> ./configure --prefix=/usr/local/Cellar/couchdb/1.1.0 --localstatedir=/usr/local/var --sysconfdir=/usr/local/etc --with-erlang=/usr/local/lib/erl
    ==> make
    ==> make install
    Making install in bin
    test -z "/usr/local/Cellar/couchdb/1.1.0/bin" || ../build-aux/install-sh -c -d "/usr/local/Cellar/couchdb/1.1.0/bin"
    test -z "/usr/local/Cellar/couchdb/1.1.0/share/man/man1" || ../build-aux/install-sh -c -d "/usr/local/Cellar/couchdb/1.1.0/share/man/man1"
     /usr/bin/install -c 'couchdb' '/usr/local/Cellar/couchdb/1.1.0/bin/couchdb'
     /usr/bin/install -c 'couchjs' '/usr/local/Cellar/couchdb/1.1.0/bin/couchjs'
    Making install in etc
    Making install in couchdb
    make[3]: Nothing to be done for `install-exec-am'.
    test -z "/usr/local/etc/couchdb" || ../../build-aux/install-sh -c -d "/usr/local/etc/couchdb"
     /usr/bin/install -c -m 644 'default.ini' '/usr/local/etc/couchdb/default.ini'
    make  install-data-hook
    if test ! -f "/usr/local/etc/couchdb/local.ini"; then \
    	    cp ./local.ini "/usr/local/etc/couchdb/local.ini"; \
    	fi
    if test ! "../../build-aux/install-sh -c -d" = ""; then \
    	    ../../build-aux/install-sh -c -d "/usr/local/etc/couchdb/default.d"; \
    	    ../../build-aux/install-sh -c -d "/usr/local/etc/couchdb/local.d"; \
    	else \
    	    echo "WARNING: You may have to create these directories by hand."; \
    	    mkdir -p "/usr/local/etc/couchdb/default.d"; \
    	    mkdir -p "/usr/local/etc/couchdb/local.d"; \
    	fi
    Making install in default
    make[3]: Nothing to be done for `install-exec-am'.
    make[3]: Nothing to be done for `install-data-am'.
    Making install in init
    make[3]: Nothing to be done for `install-exec-am'.
    make[3]: Nothing to be done for `install-data-am'.
    Making install in launchd
    make[3]: Nothing to be done for `install-exec-am'.
    make[3]: Nothing to be done for `install-data-am'.
    Making install in logrotate.d
    make[3]: Nothing to be done for `install-exec-am'.
    make[3]: Nothing to be done for `install-data-am'.
    Making install in windows
    make[3]: Nothing to be done for `install-exec-am'.
    make[3]: Nothing to be done for `install-data-am'.
    test -z "/usr/local/etc" || ../build-aux/install-sh -c -d "/usr/local/etc"
    test -z "" || ../build-aux/install-sh -c -d ""
    test -z "/usr/local/Cellar/couchdb/1.1.0/Library/LaunchDaemons" || ../build-aux/install-sh -c -d "/usr/local/Cellar/couchdb/1.1.0/Library/LaunchDaemons"
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'logrotate.d/couchdb' '/usr/local/etc/logrotate.d/couchdb'
     /usr/bin/install -c -m 644 'launchd/org.apache.couchdb.plist' '/usr/local/Cellar/couchdb/1.1.0/Library/LaunchDaemons/org.apache.couchdb.plist'
    make  install-data-hook
    if test -n ""; then \
    	    chmod +x "/couchdb"; \
    	fi
    Making install in src
    Making install in couchdb
    Making install in priv
    make[4]: Nothing to be done for `install-exec-am'.
    test -z "/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/priv" || ../../../build-aux/install-sh -c -d "/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/priv"
    test -z "/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/priv" || ../../../build-aux/install-sh -c -d "/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/priv"
    test -z "/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/priv/lib" || ../../../build-aux/install-sh -c -d "/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/priv/lib"
    test -z "/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/bin" || ../../../build-aux/install-sh -c -d "/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/bin"
     /usr/bin/install -c -m 644 'stat_descriptions.cfg' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/priv/stat_descriptions.cfg'
      /bin/sh ../../../libtool --mode=install /usr/bin/install -c 'couchspawnkillable' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/priv/couchspawnkillable'
     /bin/sh ../../../libtool --mode=install /usr/bin/install -c  'couch_icu_driver.la' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/priv/lib/couch_icu_driver.la'
      /bin/sh ../../../libtool --mode=install /usr/bin/install -c 'couchjs' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/bin/couchjs'
    libtool: install: /usr/bin/install -c couchspawnkillable /usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/priv/couchspawnkillable
    libtool: install: /usr/bin/install -c .libs/couch_icu_driver.so /usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/priv/lib/couch_icu_driver.so
    libtool: install: /usr/bin/install -c couchjs /usr/local/Cellar/couchdb/1.1.0/lib/couchdb/bin/couchjs
    libtool: install: /usr/bin/install -c .libs/couch_icu_driver.lai /usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/priv/lib/couch_icu_driver.la
    ----------------------------------------------------------------------
    Libraries have been installed in:
       /usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/priv/lib
    
    If you ever happen to want to link against installed libraries
    in a given directory, LIBDIR, you must either use libtool, and
    specify the full pathname of the library, or use the `-LLIBDIR'
    flag during linking and do at least one of the following:
       - add LIBDIR to the `DYLD_LIBRARY_PATH' environment variable
         during execution
    
    See any operating system documentation about shared libraries for
    more information, such as the ld(1) and ld.so(8) manual pages.
    ----------------------------------------------------------------------
    make  install-data-hook
    if test -f "/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/priv/lib/couch_icu_driver"; then \
    	    rm -f "/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/priv/lib/couch_icu_driver.so"; \
    	    cd "/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/priv/lib" && \
    	        ln -s couch_icu_driver couch_icu_driver.so; \
    	fi
    make[4]: Nothing to be done for `install-exec-am'.
    test -z "/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin" || ../../build-aux/install-sh -c -d "/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin"
    test -z "/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/include" || ../../build-aux/install-sh -c -d "/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/include"
     /usr/bin/install -c -m 644 'couch_db.hrl' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/include/couch_db.hrl'
     /usr/bin/install -c -m 644 'couch.app' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch.app'
     /usr/bin/install -c -m 644 'couch_js_functions.hrl' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/include/couch_js_functions.hrl'
     /usr/bin/install -c -m 644 'couch.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch.beam'
     /usr/bin/install -c -m 644 'couch_app.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_app.beam'
     /usr/bin/install -c -m 644 'couch_auth_cache.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_auth_cache.beam'
     /usr/bin/install -c -m 644 'couch_btree.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_btree.beam'
     /usr/bin/install -c -m 644 'couch_changes.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_changes.beam'
     /usr/bin/install -c -m 644 'couch_config.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_config.beam'
     /usr/bin/install -c -m 644 'couch_config_writer.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_config_writer.beam'
     /usr/bin/install -c -m 644 'couch_db.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_db.beam'
     /usr/bin/install -c -m 644 'couch_db_update_notifier.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_db_update_notifier.beam'
     /usr/bin/install -c -m 644 'couch_db_update_notifier_sup.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_db_update_notifier_sup.beam'
     /usr/bin/install -c -m 644 'couch_doc.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_doc.beam'
     /usr/bin/install -c -m 644 'couch_event_sup.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_event_sup.beam'
     /usr/bin/install -c -m 644 'couch_external_manager.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_external_manager.beam'
     /usr/bin/install -c -m 644 'couch_external_server.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_external_server.beam'
     /usr/bin/install -c -m 644 'couch_file.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_file.beam'
     /usr/bin/install -c -m 644 'couch_httpd.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_httpd.beam'
     /usr/bin/install -c -m 644 'couch_httpd_db.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_httpd_db.beam'
     /usr/bin/install -c -m 644 'couch_httpd_auth.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_httpd_auth.beam'
     /usr/bin/install -c -m 644 'couch_httpd_oauth.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_httpd_oauth.beam'
     /usr/bin/install -c -m 644 'couch_httpd_proxy.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_httpd_proxy.beam'
     /usr/bin/install -c -m 644 'couch_httpd_external.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_httpd_external.beam'
     /usr/bin/install -c -m 644 'couch_httpd_show.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_httpd_show.beam'
     /usr/bin/install -c -m 644 'couch_httpd_view.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_httpd_view.beam'
     /usr/bin/install -c -m 644 'couch_httpd_misc_handlers.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_httpd_misc_handlers.beam'
     /usr/bin/install -c -m 644 'couch_httpd_rewrite.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_httpd_rewrite.beam'
     /usr/bin/install -c -m 644 'couch_httpd_stats_handlers.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_httpd_stats_handlers.beam'
     /usr/bin/install -c -m 644 'couch_httpd_vhost.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_httpd_vhost.beam'
     /usr/bin/install -c -m 644 'couch_key_tree.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_key_tree.beam'
     /usr/bin/install -c -m 644 'couch_log.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_log.beam'
     /usr/bin/install -c -m 644 'couch_native_process.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_native_process.beam'
     /usr/bin/install -c -m 644 'couch_os_daemons.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_os_daemons.beam'
     /usr/bin/install -c -m 644 'couch_os_process.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_os_process.beam'
     /usr/bin/install -c -m 644 'couch_query_servers.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_query_servers.beam'
     /usr/bin/install -c -m 644 'couch_ref_counter.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_ref_counter.beam'
     /usr/bin/install -c -m 644 'couch_rep.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_rep.beam'
     /usr/bin/install -c -m 644 'couch_rep_att.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_rep_att.beam'
     /usr/bin/install -c -m 644 'couch_rep_changes_feed.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_rep_changes_feed.beam'
     /usr/bin/install -c -m 644 'couch_rep_httpc.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_rep_httpc.beam'
     /usr/bin/install -c -m 644 'couch_rep_missing_revs.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_rep_missing_revs.beam'
     /usr/bin/install -c -m 644 'couch_rep_reader.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_rep_reader.beam'
     /usr/bin/install -c -m 644 'couch_rep_sup.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_rep_sup.beam'
     /usr/bin/install -c -m 644 'couch_rep_writer.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_rep_writer.beam'
     /usr/bin/install -c -m 644 'couch_replication_manager.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_replication_manager.beam'
     /usr/bin/install -c -m 644 'couch_server.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_server.beam'
     /usr/bin/install -c -m 644 'couch_server_sup.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_server_sup.beam'
     /usr/bin/install -c -m 644 'couch_stats_aggregator.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_stats_aggregator.beam'
     /usr/bin/install -c -m 644 'couch_stats_collector.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_stats_collector.beam'
     /usr/bin/install -c -m 644 'couch_stream.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_stream.beam'
     /usr/bin/install -c -m 644 'couch_task_status.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_task_status.beam'
     /usr/bin/install -c -m 644 'couch_util.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_util.beam'
     /usr/bin/install -c -m 644 'couch_uuids.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_uuids.beam'
     /usr/bin/install -c -m 644 'couch_view.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_view.beam'
     /usr/bin/install -c -m 644 'couch_view_compactor.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_view_compactor.beam'
     /usr/bin/install -c -m 644 'couch_view_updater.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_view_updater.beam'
     /usr/bin/install -c -m 644 'couch_view_group.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_view_group.beam'
     /usr/bin/install -c -m 644 'couch_db_updater.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_db_updater.beam'
     /usr/bin/install -c -m 644 'couch_work_queue.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/couch-1.1.0/ebin/couch_work_queue.beam'
    Making install in erlang-oauth
    make[3]: Nothing to be done for `install-exec-am'.
    test -z "/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/erlang-oauth/ebin" || ../../build-aux/install-sh -c -d "/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/erlang-oauth/ebin"
     /usr/bin/install -c -m 644 'oauth.app' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/erlang-oauth/ebin/oauth.app'
     /usr/bin/install -c -m 644 'oauth.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/erlang-oauth/ebin/oauth.beam'
     /usr/bin/install -c -m 644 'oauth_hmac_sha1.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/erlang-oauth/ebin/oauth_hmac_sha1.beam'
     /usr/bin/install -c -m 644 'oauth_http.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/erlang-oauth/ebin/oauth_http.beam'
     /usr/bin/install -c -m 644 'oauth_plaintext.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/erlang-oauth/ebin/oauth_plaintext.beam'
     /usr/bin/install -c -m 644 'oauth_unix.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/erlang-oauth/ebin/oauth_unix.beam'
     /usr/bin/install -c -m 644 'oauth_uri.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/erlang-oauth/ebin/oauth_uri.beam'
    Making install in etap
    make[3]: Nothing to be done for `install-exec-am'.
    test -z "/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/etap/ebin" || ../../build-aux/install-sh -c -d "/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/etap/ebin"
     /usr/bin/install -c -m 644 'etap.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/etap/ebin/etap.beam'
     /usr/bin/install -c -m 644 'etap_application.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/etap/ebin/etap_application.beam'
     /usr/bin/install -c -m 644 'etap_can.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/etap/ebin/etap_can.beam'
     /usr/bin/install -c -m 644 'etap_exception.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/etap/ebin/etap_exception.beam'
     /usr/bin/install -c -m 644 'etap_process.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/etap/ebin/etap_process.beam'
     /usr/bin/install -c -m 644 'etap_report.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/etap/ebin/etap_report.beam'
     /usr/bin/install -c -m 644 'etap_request.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/etap/ebin/etap_request.beam'
     /usr/bin/install -c -m 644 'etap_string.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/etap/ebin/etap_string.beam'
     /usr/bin/install -c -m 644 'etap_web.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/etap/ebin/etap_web.beam'
    Making install in ibrowse
    make[3]: Nothing to be done for `install-exec-am'.
    test -z "/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/ibrowse-2.2.0/ebin" || ../../build-aux/install-sh -c -d "/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/ibrowse-2.2.0/ebin"
     /usr/bin/install -c -m 644 'ibrowse.app' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/ibrowse-2.2.0/ebin/ibrowse.app'
     /usr/bin/install -c -m 644 'ibrowse.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/ibrowse-2.2.0/ebin/ibrowse.beam'
     /usr/bin/install -c -m 644 'ibrowse_app.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/ibrowse-2.2.0/ebin/ibrowse_app.beam'
     /usr/bin/install -c -m 644 'ibrowse_http_client.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/ibrowse-2.2.0/ebin/ibrowse_http_client.beam'
     /usr/bin/install -c -m 644 'ibrowse_lb.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/ibrowse-2.2.0/ebin/ibrowse_lb.beam'
     /usr/bin/install -c -m 644 'ibrowse_lib.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/ibrowse-2.2.0/ebin/ibrowse_lib.beam'
     /usr/bin/install -c -m 644 'ibrowse_sup.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/ibrowse-2.2.0/ebin/ibrowse_sup.beam'
     /usr/bin/install -c -m 644 'ibrowse_test.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/ibrowse-2.2.0/ebin/ibrowse_test.beam'
    Making install in mochiweb
    make[3]: Nothing to be done for `install-exec-am'.
    test -z "/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin" || ../../build-aux/install-sh -c -d "/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin"
     /usr/bin/install -c -m 644 'mochifmt.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochifmt.beam'
     /usr/bin/install -c -m 644 'mochifmt_records.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochifmt_records.beam'
     /usr/bin/install -c -m 644 'mochifmt_std.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochifmt_std.beam'
     /usr/bin/install -c -m 644 'mochiglobal.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochiglobal.beam'
     /usr/bin/install -c -m 644 'mochihex.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochihex.beam'
     /usr/bin/install -c -m 644 'mochijson.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochijson.beam'
     /usr/bin/install -c -m 644 'mochijson2.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochijson2.beam'
     /usr/bin/install -c -m 644 'mochilists.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochilists.beam'
     /usr/bin/install -c -m 644 'mochilogfile2.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochilogfile2.beam'
     /usr/bin/install -c -m 644 'mochinum.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochinum.beam'
     /usr/bin/install -c -m 644 'mochitemp.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochitemp.beam'
     /usr/bin/install -c -m 644 'mochiutf8.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochiutf8.beam'
     /usr/bin/install -c -m 644 'mochiweb.app' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochiweb.app'
     /usr/bin/install -c -m 644 'mochiweb.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochiweb.beam'
     /usr/bin/install -c -m 644 'mochiweb_acceptor.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochiweb_acceptor.beam'
     /usr/bin/install -c -m 644 'mochiweb_app.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochiweb_app.beam'
     /usr/bin/install -c -m 644 'mochiweb_charref.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochiweb_charref.beam'
     /usr/bin/install -c -m 644 'mochiweb_cookies.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochiweb_cookies.beam'
     /usr/bin/install -c -m 644 'mochiweb_cover.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochiweb_cover.beam'
     /usr/bin/install -c -m 644 'mochiweb_echo.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochiweb_echo.beam'
     /usr/bin/install -c -m 644 'mochiweb_headers.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochiweb_headers.beam'
     /usr/bin/install -c -m 644 'mochiweb_html.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochiweb_html.beam'
     /usr/bin/install -c -m 644 'mochiweb_http.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochiweb_http.beam'
     /usr/bin/install -c -m 644 'mochiweb_io.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochiweb_io.beam'
     /usr/bin/install -c -m 644 'mochiweb_mime.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochiweb_mime.beam'
     /usr/bin/install -c -m 644 'mochiweb_multipart.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochiweb_multipart.beam'
     /usr/bin/install -c -m 644 'mochiweb_request.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochiweb_request.beam'
     /usr/bin/install -c -m 644 'mochiweb_response.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochiweb_response.beam'
     /usr/bin/install -c -m 644 'mochiweb_skel.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochiweb_skel.beam'
     /usr/bin/install -c -m 644 'mochiweb_socket.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochiweb_socket.beam'
     /usr/bin/install -c -m 644 'mochiweb_socket_server.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochiweb_socket_server.beam'
     /usr/bin/install -c -m 644 'mochiweb_sup.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochiweb_sup.beam'
     /usr/bin/install -c -m 644 'mochiweb_util.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/mochiweb_util.beam'
     /usr/bin/install -c -m 644 'reloader.beam' '/usr/local/Cellar/couchdb/1.1.0/lib/couchdb/erlang/lib/mochiweb-7c2bc2/ebin/reloader.beam'
    make[3]: Nothing to be done for `install-exec-am'.
    make[3]: Nothing to be done for `install-data-am'.
    Making install in share
    make[2]: Nothing to be done for `install-exec-am'.
    test -z "/usr/local/Cellar/couchdb/1.1.0/share/couchdb" || ../build-aux/install-sh -c -d "/usr/local/Cellar/couchdb/1.1.0/share/couchdb"
    test -z "/usr/local/Cellar/couchdb/1.1.0/share/couchdb" || ../build-aux/install-sh -c -d "/usr/local/Cellar/couchdb/1.1.0/share/couchdb"
    mkdir: /usr/local/Cellar/couchdb/1.1.0/share/couchdb: File exists
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/config.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/config.html'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c 'server/main.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/server/main.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/couch_tests.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/couch_tests.html'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/custom_test.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/custom_test.html'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/database.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/database.html'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/session.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/session.html'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/dialog/_admin_party.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/dialog/_admin_party.html'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/dialog/_change_password.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/dialog/_change_password.html'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/dialog/_compact_cleanup.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/dialog/_compact_cleanup.html'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/dialog/_create_admin.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/dialog/_create_admin.html'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/dialog/_login.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/dialog/_login.html'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/dialog/_signup.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/dialog/_signup.html'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/dialog/_create_database.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/dialog/_create_database.html'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/dialog/_create_config.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/dialog/_create_config.html'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/dialog/_delete_database.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/dialog/_delete_database.html'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/dialog/_delete_document.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/dialog/_delete_document.html'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/dialog/_database_security.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/dialog/_database_security.html'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/dialog/_share_test_reports.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/dialog/_share_test_reports.html'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/dialog/_save_view_as.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/dialog/_save_view_as.html'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/dialog/_upload_attachment.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/dialog/_upload_attachment.html'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/document.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/document.html'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/favicon.ico' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/favicon.ico'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/add.png' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/add.png'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/apply.gif' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/apply.gif'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/bg.png' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/bg.png'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/cancel.gif' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/cancel.gif'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/compact.png' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/compact.png'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/delete-mini.png' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/delete-mini.png'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/delete.png' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/delete.png'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/grippie.gif' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/grippie.gif'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/hgrad.gif' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/hgrad.gif'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/key.png' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/key.png'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/load.png' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/load.png'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/logo.png' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/logo.png'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/order-asc.gif' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/order-asc.gif'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/order-desc.gif' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/order-desc.gif'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/path.gif' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/path.gif'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/progress.gif' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/progress.gif'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/rarrow.png' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/rarrow.png'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/run-mini.png' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/run-mini.png'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/run.png' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/run.png'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/running.png' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/running.png'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/save.png' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/save.png'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/sidebar-toggle.png' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/sidebar-toggle.png'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/spinner.gif' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/spinner.gif'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/spinner_33.gif' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/spinner_33.gif'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/spinner_6b.gif' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/spinner_6b.gif'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/test_failure.gif' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/test_failure.gif'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/test_success.gif' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/test_success.gif'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/thead-key.gif' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/thead-key.gif'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/thead.gif' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/thead.gif'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/toggle-collapse.gif' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/toggle-collapse.gif'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/toggle-expand.gif' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/toggle-expand.gif'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/image/twisty.gif' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/image/twisty.gif'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/index.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/index.html'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/replicator.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/replicator.html'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/couch.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/couch.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/couch_tests.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/couch_tests.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/couch_test_runner.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/couch_test_runner.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/futon.browse.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/futon.browse.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/futon.format.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/futon.format.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/futon.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/futon.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/jquery.couch.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/jquery.couch.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/jquery.dialog.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/jquery.dialog.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/jquery.editinline.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/jquery.editinline.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/jquery.form.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/jquery.form.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/jquery.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/jquery.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/jquery-ui-1.8.11.custom.min.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/jquery-ui-1.8.11.custom.min.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/jquery.resizer.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/jquery.resizer.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/jquery.suggest.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/jquery.suggest.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/json2.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/json2.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/jspec/jspec.css' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/jspec/jspec.css'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/jspec/jspec.jquery.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/jspec/jspec.jquery.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/jspec/jspec.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/jspec/jspec.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/jspec/jspec.xhr.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/jspec/jspec.xhr.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/oauth.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/oauth.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/sha1.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/sha1.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/base64.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/base64.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/all_docs.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/all_docs.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/attachments.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/attachments.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/attachments_multipart.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/attachments_multipart.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/attachment_conflicts.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/attachment_conflicts.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/attachment_names.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/attachment_names.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/attachment_paths.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/attachment_paths.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/attachment_ranges.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/attachment_ranges.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/attachment_views.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/attachment_views.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/auth_cache.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/auth_cache.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/basics.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/basics.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/batch_save.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/batch_save.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/bulk_docs.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/bulk_docs.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/changes.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/changes.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/compact.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/compact.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/config.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/config.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/conflicts.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/conflicts.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/content_negotiation.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/content_negotiation.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/cookie_auth.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/cookie_auth.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/copy_doc.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/copy_doc.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/delayed_commits.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/delayed_commits.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/design_docs.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/design_docs.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/design_options.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/design_options.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/design_paths.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/design_paths.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/erlang_views.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/erlang_views.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/etags_head.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/etags_head.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/etags_views.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/etags_views.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/form_submit.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/form_submit.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/http.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/http.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/invalid_docids.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/invalid_docids.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/jsonp.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/jsonp.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/large_docs.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/large_docs.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/list_views.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/list_views.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/lorem.txt' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/lorem.txt'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/lorem_b64.txt' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/lorem_b64.txt'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/lots_of_docs.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/lots_of_docs.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/method_override.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/method_override.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/multiple_rows.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/multiple_rows.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/oauth.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/oauth.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/proxyauth.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/proxyauth.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/purge.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/purge.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/reader_acl.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/reader_acl.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/recreate_doc.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/recreate_doc.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/reduce.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/reduce.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/reduce_builtin.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/reduce_builtin.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/reduce_false.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/reduce_false.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/reduce_false_temp.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/reduce_false_temp.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/replication.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/replication.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/replicator_db.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/replicator_db.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/rev_stemming.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/rev_stemming.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/rewrite.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/rewrite.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/security_validation.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/security_validation.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/show_documents.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/show_documents.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/stats.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/stats.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/update_documents.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/update_documents.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/users_db.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/users_db.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/utf8.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/utf8.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/uuids.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/uuids.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/view_collation.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/view_collation.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/view_collation_raw.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/view_collation_raw.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/view_conflicts.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/view_conflicts.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/view_compaction.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/view_compaction.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/view_errors.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/view_errors.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/view_include_docs.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/view_include_docs.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/view_multi_key_all_docs.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/view_multi_key_all_docs.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/view_multi_key_design.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/view_multi_key_design.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/view_multi_key_temp.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/view_multi_key_temp.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/view_offsets.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/view_offsets.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/view_update_seq.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/view_update_seq.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/view_pagination.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/view_pagination.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/view_sandboxing.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/view_sandboxing.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/script/test/view_xml.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/script/test/view_xml.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/spec/couch_js_class_methods_spec.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/spec/couch_js_class_methods_spec.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/spec/couch_js_instance_methods_1_spec.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/spec/couch_js_instance_methods_1_spec.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/spec/couch_js_instance_methods_2_spec.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/spec/couch_js_instance_methods_2_spec.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/spec/couch_js_instance_methods_3_spec.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/spec/couch_js_instance_methods_3_spec.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/spec/custom_helpers.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/spec/custom_helpers.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/spec/jquery_couch_js_class_methods_spec.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/spec/jquery_couch_js_class_methods_spec.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/spec/jquery_couch_js_instance_methods_1_spec.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/spec/jquery_couch_js_instance_methods_1_spec.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/spec/jquery_couch_js_instance_methods_2_spec.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/spec/jquery_couch_js_instance_methods_2_spec.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/spec/jquery_couch_js_instance_methods_3_spec.js' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/spec/jquery_couch_js_instance_methods_3_spec.js'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/spec/run.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/spec/run.html'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/status.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/status.html'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/style/jquery-ui-1.8.11.custom.css' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/style/jquery-ui-1.8.11.custom.css'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/style/layout.css' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/style/layout.css'
     /bin/sh /private/tmp/homebrew-couchdb-1.1.0-9tU5/apache-couchdb-91d04b4/build-aux/install-sh -c -m 644 'www/_sidebar.html' '/usr/local/Cellar/couchdb/1.1.0/share/couchdb/www/_sidebar.html'
    Making install in test
    Making install in bench
    make[3]: Nothing to be done for `install-exec-am'.
    make[3]: Nothing to be done for `install-data-am'.
    Making install in etap
    make[3]: Nothing to be done for `install-exec-am'.
    make[3]: Nothing to be done for `install-data-am'.
    Making install in javascript
    make[3]: Nothing to be done for `install-exec-am'.
    make[3]: Nothing to be done for `install-data-am'.
    Making install in view_server
    make[3]: Nothing to be done for `install-exec-am'.
    make[3]: Nothing to be done for `install-data-am'.
    make[3]: Nothing to be done for `install-exec-am'.
    make[3]: Nothing to be done for `install-data-am'.
    Making install in var
    make[2]: Nothing to be done for `install-exec-am'.
    make  install-data-hook
    if test ! "../build-aux/install-sh -c -d" = ""; then \
    	    ../build-aux/install-sh -c -d "/usr/local/var/lib/couchdb"; \
    	    ../build-aux/install-sh -c -d "/usr/local/var/log/couchdb"; \
    	    ../build-aux/install-sh -c -d "/usr/local/var/run/couchdb"; \
    	else \
    	    echo "WARNING: You may have to create these directories by hand."; \
    	    mkdir -p "/usr/local/var/lib/couchdb"; \
    	    mkdir -p "/usr/local/var/log/couchdb"; \
    	    mkdir -p "/usr/local/var/run/couchdb"; \
    	fi
    mkdir: /usr/local/var/lib/couchdb: Permission denied
    mkdir: /usr/local/var/run/couchdb: Permission denied
    make[3]: *** [install-data-hook] Error 1
    make[2]: *** [install-data-am] Error 2
    make[1]: *** [install-am] Error 2
    make: *** [install-recursive] Error 1
    ==> Exit Status: 2
    http://github.com/mxcl/homebrew/blob/master/Library/Formula/couchdb.rb#L24
    ==> Environment
    HOMEBREW_VERSION: 0.8
    HEAD: (none)
    HOMEBREW_PREFIX: /usr/local
    HOMEBREW_CELLAR: /usr/local/Cellar
    HOMEBREW_REPOSITORY: /usr/local
    HOMEBREW_LIBRARY_PATH: /usr/local/Library/Homebrew
    Hardware: quad-core 64-bit arrandale
    OS X: 10.6.7
    Kernel Architecture: i386
    Ruby: 1.8.7-174
    /usr/bin/ruby => /System/Library/Frameworks/Ruby.framework/Versions/1.8/usr/bin/ruby
    Xcode: 4.0.2
    GCC-4.0: build 5494 
    GCC-4.2: build 5666 
    LLVM: build 2335 
    MacPorts or Fink? false
    X11 installed? true
    ==> Build Flags
    CC: /usr/bin/cc => /usr/llvm-gcc-4.2/bin/llvm-gcc-4.2
    CXX: /usr/bin/c++ => /usr/bin/c++-4.2
    LD: /usr/bin/cc => /usr/llvm-gcc-4.2/bin/llvm-gcc-4.2
    CFLAGS: -O3 -w -pipe
    CXXFLAGS: -O3 -w -pipe
    CPPFLAGS: -I/usr/local/Cellar/icu4c/4.4.1/include
    LDFLAGS: -L/usr/local/Cellar/icu4c/4.4.1/lib
    MAKEFLAGS: -j4
    PKG_CONFIG_PATH: /usr/local/Cellar/icu4c/4.4.1/lib/pkgconfig
    
    Error: Failed executing: make install 
    Please report this bug: https://github.com/mxcl/homebrew/wiki/new-issue
    
    Also try:
      `brew doctor` to check your setup for common problems.
      `brew missing` to check installed packages for missing deps.
    
