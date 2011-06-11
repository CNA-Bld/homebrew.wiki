RonsMacBookPro:local rpomeroy$ brew install riak
==> Downloading http://downloads.basho.com/riak/riak-0.14/riak-0.14.2.tar.gz
File already downloaded in /Users/rpomeroy/Library/Caches/Homebrew
==> make all rel
fatal: Not a git repository (or any of the parent directories): .git
./rebar get-deps
fatal: Not a git repository (or any of the parent directories): .git
fatal: Not a git repository (or any of the parent directories): .git
fatal: Not a git repository (or any of the parent directories): .git
==> cluster_info (get-deps)
==> skerl (get-deps)
==> protobuffs (get-deps)
==> basho_stats (get-deps)
==> mochiweb (get-deps)
==> webmachine (get-deps)
==> riak_core (get-deps)
==> riakc (get-deps)
==> luke (get-deps)
==> erlang_js (get-deps)
==> bitcask (get-deps)
==> ebloom (get-deps)
==> eper (get-deps)
==> riak_kv (get-deps)
==> luwak (get-deps)
==> riak_err (get-deps)
==> rel (get-deps)
==> riak-0.14.2 (get-deps)
./rebar compile
fatal: Not a git repository (or any of the parent directories): .git
fatal: Not a git repository (or any of the parent directories): .git
fatal: Not a git repository (or any of the parent directories): .git
==> cluster_info (compile)
WARNING: option deprecated
Config option 'fail_on_warning' has been deprecated
in favor of 'warnings_as_errors'.
'fail_on_warning' will be removed once OTP R15 is released.

Compiled src/cluster_info_ex.erl
Compiled src/cluster_info.erl
==> skerl (compile)
WARNING: option deprecated
Config option 'fail_on_warning' has been deprecated
in favor of 'warnings_as_errors'.
'fail_on_warning' will be removed once OTP R15 is released.

Compiled src/skerl.erl
Compiled src/hex.erl
Compiling c_src/skein.c
Compiling c_src/skein_api.c
Compiling c_src/skein_block.c
Compiling c_src/skein_debug.c
Compiling c_src/skerl_nifs.c
==> protobuffs (compile)
Compiled src/protobuffs.erl
Compiled src/protobuffs_compile.erl
Compiled src/protobuffs_parser.erl
Compiled src/pokemon_pb.erl
==> basho_stats (compile)
WARNING: option deprecated
Config option 'fail_on_warning' has been deprecated
in favor of 'warnings_as_errors'.
'fail_on_warning' will be removed once OTP R15 is released.

Compiled src/basho_stats_utils.erl
Compiled src/basho_stats_rv.erl
Compiled src/basho_stats_sample.erl
Compiled src/basho_stats_histogram.erl
==> mochiweb (compile)
WARNING: option deprecated
Config option 'fail_on_warning' has been deprecated
in favor of 'warnings_as_errors'.
'fail_on_warning' will be removed once OTP R15 is released.

Compiled src/mochiweb_sup.erl
Compiled src/reloader.erl
Compiled src/mochiweb_socket.erl
Compiled src/mochiweb_skel.erl
Compiled src/mochiweb_socket_server.erl
Compiled src/mochiweb_response.erl
Compiled src/mochiweb_util.erl
Compiled src/mochiweb_request.erl
Compiled src/mochiweb_mime.erl
Compiled src/mochiweb_io.erl
Compiled src/mochiweb_multipart.erl
Compiled src/mochiweb_http.erl
Compiled src/mochiweb_echo.erl
Compiled src/mochiweb_cover.erl
Compiled src/mochiweb_headers.erl
Compiled src/mochiweb_cookies.erl
Compiled src/mochiweb_app.erl
Compiled src/mochiweb_charref.erl
Compiled src/mochiweb_acceptor.erl
Compiled src/mochiweb.erl
Compiled src/mochiweb_html.erl
Compiled src/mochiutf8.erl
Compiled src/mochitemp.erl
Compiled src/mochilogfile2.erl
Compiled src/mochilists.erl
Compiled src/mochinum.erl
Compiled src/mochihex.erl
Compiled src/mochiglobal.erl
Compiled src/mochifmt_std.erl
Compiled src/mochifmt_records.erl
Compiled src/mochijson.erl
Compiled src/mochifmt.erl
Compiled src/mochijson2.erl
==> webmachine (compile)
WARNING: option deprecated
Config option 'fail_on_warning' has been deprecated
in favor of 'warnings_as_errors'.
'fail_on_warning' will be removed once OTP R15 is released.

Compiled src/webmachine_util.erl
Compiled src/webmachine_sup.erl
Compiled src/wmtrace_resource.erl
Compiled src/wrq.erl
Compiled src/webmachine_router.erl
Compiled src/webmachine_resource.erl
Compiled src/webmachine_perf_logger.erl
Compiled src/webmachine_mochiweb.erl
Compiled src/webmachine_logger.erl
Compiled src/webmachine_multipart.erl
Compiled src/webmachine_error_handler.erl
Compiled src/webmachine_deps.erl
Compiled src/webmachine_decision_core.erl
Compiled src/webmachine_app.erl
Compiled src/webmachine.erl
Compiled src/webmachine_request.erl
Compiled src/webmachine_dispatcher.erl
==> riak_core (compile)
Compiling src/riak_core.proto
WARNING: option deprecated
Config option 'fail_on_warning' has been deprecated
in favor of 'warnings_as_errors'.
'fail_on_warning' will be removed once OTP R15 is released.

Compiled src/gen_nb_server.erl
Compiled src/gen_server2.erl
Compiled src/riak_core_vnode.erl
Compiled src/spiraltime.erl
Compiled src/riak_core_wm_urlmap.erl
Compiled src/riak_core_web.erl
Compiled src/riak_core_vnode_sup.erl
Compiled src/vclock.erl
Compiled src/riak_core_vnode_master.erl
Compiled src/riak_core_util.erl
Compiled src/riak_core_sup.erl
Compiled src/slide.erl
Compiled src/riak_core_ring_util.erl
Compiled src/riak_core_test_util.erl
Compiled src/riak_core_ring_handler.erl
Compiled src/riak_core_ring_events.erl
Compiled src/riak_core_node_watcher_events.erl
Compiled src/riak_core_ring_manager.erl
Compiled src/riak_core_node_watcher.erl
Compiled src/riak_core_handoff_sender.erl
Compiled src/riak_core_handoff_receiver.erl
Compiled src/riak_core_handoff_manager.erl
Compiled src/riak_core_handoff_listener.erl
Compiled src/riak_core_gossip.erl
Compiled src/riak_core_ring.erl
Compiled src/riak_core_cinfo_core.erl
Compiled src/riak_core_claim.erl
Compiled src/riak_core_app.erl
Compiled src/riak_core_bucket.erl
Compiled src/riak_core.erl
Compiled src/process_proxy.erl
Compiled src/riak_core_apl.erl
Compiled src/riak_core_cinfo_basic.erl
Compiled src/priority_queue.erl
Compiled src/json_pp.erl
Compiled src/bloom.erl
Compiled src/app_helper.erl
Compiled src/merkerl.erl
Compiled src/chash.erl
==> riakc (compile)
Compiling src/riakclient.proto
WARNING: option deprecated
Config option 'fail_on_warning' has been deprecated
in favor of 'warnings_as_errors'.
'fail_on_warning' will be removed once OTP R15 is released.

Compiled src/riakc_obj.erl
Compiled src/riakc_pb.erl
src/riakc_pb_socket.erl:62: type ip_address() undefined
make: *** [compile] Error 1
==> Exit Status: 2
http://github.com/mxcl/homebrew/blob/master/Library/Formula/riak.rb#L20
==> Environment
HOMEBREW_VERSION: 0.8
HEAD: a1df6353d3ab744a9fc7496ea4afc82aaed4fb80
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

Error: Failed executing: make all rel 
Please report this bug: https://github.com/mxcl/homebrew/wiki/new-issue

Also try:
  `brew doctor` to check your setup for common problems.
  `brew missing` to check installed packages for missing deps.
RonsMacBookPro:local rpomeroy$ open https://github.com/mxcl/homebrew/wiki/new-issue
