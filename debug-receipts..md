## Simple guide to eper debugging

Eper is a toolset that is designed to simplify erlang project troubleshooting, finding bugs, profiling.

Toolset is quite limited but extremly usefull in difficult cases. Following tools to read more about:

- dtop - similar to linux top utility
- atop - top like erlang VM related information
- ntop - Network related information.
- redbug - The jewel of the eper family, tool that saves your ass quite often.

And some simple receips to get hand on it.

* redbug

1. Pattern matching calls to particular functions:
   ```
   (wgm1@127.0.0.1)6> PL = [{key1, junk}, {key2, not_junk}, {key3, junk}, {{compound_key_part1, compound_key_part2}, junk}].
   [{key1,junk},
    {key2,not_junk},
    {key3,junk},
    {{compound_key_part1,compound_key_part2},junk}]

   %% Setup redbug to catch all calls to proplists:get_value/2 with first argument bound to key2,
   %% and print the return of such calls
   %% Limit redbug hooks runing for 1000000 msec and 10 calls only(so we do not swarm erlang console with calls printout)
   (wgm1@127.0.0.1)10> redbug:start(1000000, 10, ["proplists:get_value(key2, _) -> return"]).
   {483,1}

   %% Make the call to catch!
   (wgm1@127.0.0.1)12> proplists:get_value(key2, PL).

   %% Heres redbug in action, printing all the input of call, and what has been returned
   % 17:19:09 <0.1419.0>({erlang,apply,2})
   % proplists:get_value(key2, [{key1,junk},
      {key2,not_junk},
       {key3,junk},
        {{compound_key_part1,compound_key_part2},junk}])

   % 17:19:09 <0.1419.0>({erlang,apply,2})
   % proplists:get_value/2 -> not_junk

   %% And in the end we have our function call result
   not_junk
   ```

   Similar example with a tuple key, just to see it working:

   ```
   (wgm1@127.0.0.1)14> redbug:start(1000000, 10, ["proplists:get_value({compound_key_part1, _}, _) -> return"]).
   {483,1}
   (wgm1@127.0.0.1)15> proplists:get_value({compound_key_part1, compound_key_part2}, PL).

   % 17:20:38 <0.1419.0>({erlang,apply,2})
   % proplists:get_value({compound_key_part1,compound_key_part2}, [{key1,junk},
      {key2,not_junk},
       {key3,junk},
       {{compound_key_part1,compound_key_part2},junk}])
   %% Here we see that function returns actual value before redbug prints out its return.
    junk

   % 17:20:38 <0.1419.0>({erlang,apply,2})
   % proplists:get_value/2 -> junk
   ```
   Another example, simpliest usage, hooking up lists:sort:
   ```
   (wgm1@127.0.0.1)21> redbug:start(["lists:sort([0,_,2])->return"]).
   {483,1}
   (wgm1@127.0.0.1)22> lists:sort([0,1,2]).

   % 17:24:22 <0.1419.0>({erlang,apply,2})
   % lists:sort([0,1,2])
   [0,1,2]

   % 17:24:22 <0.1419.0>({erlang,apply,2})
   % lists:sort/1 -> [0,1,2]
   ```
   Now we want to be verbose and have the output in a file, no big deal:
   ```
   (wgm1@127.0.0.1)25> Filename = "/tmp/out".
   "/tmp/out"
   (wgm1@127.0.0.1)26> redbug:start("lists:sort",[{print_file,Filename},print_msec,debug]).
   {485,2}
   (wgm1@127.0.0.1)27> lists:sort([0,1,2]).
   [0,1,2]
   (wgm1@127.0.0.1)28> redbug:stop().
   stopped
   %% Hmm, looks like another call to lists:sort has been done, I wonder who did it:
   redbug done, local_done - 2

   %% Exiting to the shell and looking at the file
   (wg_test)grepz@eternote-mac15> cat  /tmp/out

   % 17:27:54.890 <0.1419.0>({erlang,apply,2})
   % lists:sort([0,1,2])

   % 17:27:58.127 <0.1715.0>(dead)
   %% Here we see the second background call, gotcha:
   % lists:sort([{1496932078302,<<"db_master:0">>},{1496932078301,<<"db_master:1">>}])
   ```

2. Network related information example(ntop):
   ```
   (wgm1@127.0.0.1)35> ntop:start().

   name                         in     out   r_oct   r_cnt   s_oct   s_cnt   s_pnd
   #Port<0.1100>
   #Port<0.1954>
   /bin/sh                     112      52
   2/2                           0       0
   efile                         0       0
   forker                        0       0
   inet_gethost 4                0       0
   tty_sl -c -e                  0    1217
   127.0.0.3:62585               0       0       0       0       0       0       0
   localhost:4369                0       0       0       0       0       0       0
   localhost:5432                0     116      92       2     116       2       0
   localhost:5672                0       0       0       0       0       0       0
   localhost:62556               0       0       0       0       0       0       0
   (wgm1@127.0.0.1)36> ntop:stop().
   ```
3. VM related calls/mem example(atop)
   ```
   (wgm1@127.0.0.1)37> atop:calls().
   alloc     all/m deall/m reall/m   all/s  free/s reall/s   alloc    free   reall
   temp          3       3       0       9       0       0  231.9k  231.9k     122
   std          93      89       0       9       0       0    2.5k    2.0k       4
   sl          107     107       0       9       0       0   80.5k   80.5k      31
   ll           47      19       0       9       0       0   56.8k      36    1.4k
   literal       4       0       0       0       0       0     826       4       0
   fix           8       5       0       9       0       0   29.4k   27.4k       0
   exec          0       0       0       0       0       0       0       0       0
   ets           4       0       0       9       0       0    2.8k    1.0k      90
   eheap        83      69      11       9       0       0   20.6k   19.9k     918
   driver       21      20       0       9       0       0    9.1k    8.7k       0
   binary       97      86       0       9       0       0   36.1k   35.1k    4.1k
   ok
   (wgm1@127.0.0.1)38>
   ```
   VM memory allocation information:
   ```
   (wgm1@127.0.0.1)38> atop:allocs().
   [allocator,group]                  allocd    used    frac
   [ll_alloc,mbcs]                     60.3M   49.3M    0.82
   [eheap_alloc,sbcs]                  11.3M   10.2M    0.90
   [eheap_alloc,mbcs]                   8.3M    4.6M    0.55
   [literal_alloc,mbcs]                 7.3M    5.0M    0.69
   [binary_alloc,mbcs]                  5.5M    1.8M    0.32
   [ets_alloc,mbcs]                     4.0M    1.8M    0.44
   [std_alloc,mbcs]                     2.4M  627.7k    0.26
   [binary_alloc,mbcs_pool]             2.1M   85.9k    0.04
   [fix_alloc,mbcs]                     1.9M  495.0k    0.27
   [temp_alloc,mbcs]                    1.2M       0    0.00
   [driver_alloc,mbcs]                557.1k   69.6k    0.12
   [sl_alloc,mbcs]                    294.9k     808    0.00
   [temp_alloc,sbcs]                       0       0    1.00
   [std_alloc,sbcs]                        0       0    1.00
   [std_alloc,mbcs_pool]                   0       0    1.00
   [sl_alloc,sbcs]                         0       0    1.00
   [sl_alloc,mbcs_pool]                    0       0    1.00
   [ll_alloc,sbcs]                         0       0    1.00
   [ll_alloc,mbcs_pool]                    0       0    1.00
   [literal_alloc,sbcs]                    0       0    1.00
   [fix_alloc,sbcs]                        0       0    1.00
   [fix_alloc,mbcs_pool]                   0       0    1.00
   [exec_alloc,sbcs]                       0       0    1.00
   [exec_alloc,mbcs]                       0       0    1.00
   [ets_alloc,sbcs]                        0       0    1.00
   [ets_alloc,mbcs_pool]                   0       0    1.00
   [eheap_alloc,mbcs_pool]                 0       0    1.00
   [driver_alloc,sbcs]                     0       0    1.00
   [driver_alloc,mbcs_pool]                0       0    1.00
   [binary_alloc,sbcs]                     0       0    1.00
   ok
   ```

## Simple receips that may help you but is not a part of eper.

1. Check processes that have more then X messages in their mailbox.

```
Procs = lists:foldl(fun(Pid, Acc) ->
    case erlang:process_info(Pid, message_queue_len) of
        {_, Val} ->
            if
                Val >= 30 -> %% <--- Change this
                    [{Pid, Val} | Acc];
                true -> Acc
            end;
        undefined -> Acc
    end
    end, [], erlang:processes()).
```

2. Check most leaky(binary) processes.

```
%% Maybe cut list for N most leaky
lists:usort(
  fun({K1,V1},{K2,V2}) -> {V1,K1} =< {V2,K2} end,
  [try
    {_,Pre} = erlang:process_info(Pid, binary),
    erlang:garbage_collect(Pid),
    {_,Post} = erlang:process_info(Pid, binary),
    {Pid, length(Post)-length(Pre)}
  catch
    _:_ -> {Pid, 0}
    end || Pid <- processes()])
```

3. Check network in/out for sockets(needs recon)
```
rp(lists:foldl(
  fun (Port, Acc) ->
          {type, Info} = recon:port_info(Port, specific),
          Stat = proplists:get_value(statistics, Info, []),
          Recv = proplists:get_value(recv_oct, Stat, 0),
          Snd = proplists:get_value(send_oct, Stat, 0),
          case Snd > 100000 orelse Recv > 100000 of %% <--- Change this
              true ->
                  [{Port, Snd/1024/1024, Recv/1024/1024} | Acc];
              _ ->
                  Acc
          end
   end, [], recon:tcp())).
```

4. Check network/files in/out by limits
```
begin
    %% efile | tcp_inet | udp_inet | sctp_inet
    PortInfos = [ erlang:port_info(Port) || Port <- erlang:ports(), {name, "efile"} =:= erlang:port_info(Port, name) ],
    lists:foldl(
      fun (PortInfo, Acc) ->
              Input = proplists:get_value(input, PortInfo, 0),
              Output = proplists:get_value(output, PortInfo, 0),
              case Input >= 1000000 orelse Output >= 1000000 of %% <- Change this
                  true -> [PortInfo | Acc];
                  _ -> Acc
              end
      end, [], PortInfos)
end.
```
