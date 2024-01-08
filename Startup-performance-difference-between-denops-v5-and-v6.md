Before denops v6, denops spawned worker threads for each plugin to isolate the plugin environment (workers per plugins). After denops v6, denops spawns worker threads for each Vim/Neovim connection to isolate the Vim/Neovim process environment (workers per connections).

The following illustrates the startup time performance difference between v5 and v6. In the results, the term "Daily" refers to my daily environment, while "Massive" denotes an environment with 100 dummy denops plugins (generated using [denops-massive-plugins-tester](https://github.com/vim-denops/denops-massive-plugins-tester)).

The tests were performed on [v5](https://github.com/vim-denops/denops.vim/commit/8e580f03fa902cc511930cd0a848ab2643089697), [v6](https://github.com/vim-denops/denops.vim/pull/302/commits/13572512cc99e4459476305aaf4aaec23b60a4ea) with [denops-startup-recorder.vim v1.0.0](https://github.com/vim-denops/denops-startup-recorder.vim/releases/tag/v1.0.0) on the following platform

| Key | Value |
| --- | --- |
| OS | macOS Sonoma 14.2.1 |
| CPU | Apple M1 Max |
| Memory | 64 GB |
| Neovim | v0.9.5 |
| Alacritty | 0.13.0 (78fa3d6) |

### v5

#### Daily
##### Local Server

```
───────────────────────────────────────────────────────────────────────────────────────────────────
                Name          Start            End       Duration
───────────────────────────────────────────────────────────────────────────────────────────────────
DenopsProcessStarted   64.366250 ms   64.366250 ms                 ░░░▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░
            VimEnter   64.386666 ms   64.386666 ms                 ░░░▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░
         DenopsReady  132.873875 ms  132.873875 ms                 ░░░░░░▓░░░░░░░░░░░░░░░░░░░░░░░░░
                 ddu  132.981375 ms  423.586500 ms  290.605125 ms  ░░░░░░▒▓▓▓▓░░░░░░░░░░░░░░░░░░░░░
     example-minimal  133.124333 ms  358.658208 ms  225.533875 ms  ░░░░░░▒▓░░░░░░░░░░░░░░░░░░░░░░░░
             kensaku  133.218583 ms  448.602041 ms  315.383458 ms  ░░░░░░▒▓▓▓▓▓░░░░░░░░░░░░░░░░░░░░
               debug  133.324791 ms  433.948416 ms  300.623625 ms  ░░░░░░▒▒▓▓▓▓▓░░░░░░░░░░░░░░░░░░░
            issue268  133.432333 ms  359.717083 ms  226.284750 ms  ░░░░░░▒▒▓░░░░░░░░░░░░░░░░░░░░░░░
             askpass  133.539208 ms  397.972958 ms  264.433750 ms  ░░░░░░▒▒▓▓▓░░░░░░░░░░░░░░░░░░░░░
    ansi_escape_code  133.837708 ms  461.484208 ms  327.646500 ms  ░░░░░░▒▒▒▓▓▓▓▓▓░░░░░░░░░░░░░░░░░
               guise  134.033083 ms  614.968791 ms  480.935708 ms  ░░░░░░▒▒▒▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░
             silicon  134.122541 ms  451.212791 ms  317.090250 ms  ░░░░░░▒▒▒▒▓▓▓▓▓▓░░░░░░░░░░░░░░░░
    example-standard  134.212958 ms  429.090708 ms  294.877750 ms  ░░░░░░▒▒▒▒▓▓▓▓░░░░░░░░░░░░░░░░░░
          error-test  134.312000 ms  425.177791 ms  290.865791 ms  ░░░░░░▒▒▒▒▒▓▓▓▓░░░░░░░░░░░░░░░░░
              butler  134.422416 ms  441.192708 ms  306.770292 ms  ░░░░░░▒▒▒▒▒▓▓▓▓▓░░░░░░░░░░░░░░░░
          deno-cache  134.526958 ms  465.787083 ms  331.260125 ms  ░░░░░░▒▒▒▒▒▒▓▓▓▓▓▓░░░░░░░░░░░░░░
    denops-benchmark  134.646916 ms  426.110083 ms  291.463167 ms  ░░░░░░▒▒▒▒▒▒▓▓▓▓░░░░░░░░░░░░░░░░
          ai-example  134.760666 ms  629.186833 ms  494.426167 ms  ░░░░░░▒▒▒▒▒▒▒▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░
           skkeleton  134.866750 ms  499.551041 ms  364.684291 ms  ░░░░░░▒▒▒▒▒▒▒▓▓▓▓▓▓▓▓░░░░░░░░░░░
                 gin  134.970375 ms  656.495291 ms  521.524916 ms  ░░░░░░▒▒▒▒▒▒▒▒▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░
        fuzzy-motion  135.105791 ms  461.203625 ms  326.097834 ms  ░░░░░░▒▒▒▒▒▒▒▒▓▓▓▓▓▓░░░░░░░░░░░░
───────────────────────────────────────────────────────────────────────────────────────────────────
```

##### Shared Server

```
───────────────────────────────────────────────────────────────────────────────────────────────────
            Name          Start            End       Duration
───────────────────────────────────────────────────────────────────────────────────────────────────
        VimEnter   66.535041 ms   66.535041 ms                 ░░░░░▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
     DenopsReady  111.595041 ms  111.595041 ms                 ░░░░░░░░▓░░░░░░░░░░░░░░░░░░░░░░░░░░░
             ddu  111.714291 ms  441.622041 ms  329.907750 ms  ░░░░░░░░▒▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░░
 example-minimal  111.952416 ms  338.994666 ms  227.042250 ms  ░░░░░░░░▒▒▓░░░░░░░░░░░░░░░░░░░░░░░░░
         kensaku  112.164416 ms  386.085416 ms  273.921000 ms  ░░░░░░░░▒▒▒▓▓▓▓░░░░░░░░░░░░░░░░░░░░░
           debug  112.278666 ms  354.856291 ms  242.577625 ms  ░░░░░░░░▒▒▒▒▓▓░░░░░░░░░░░░░░░░░░░░░░
        issue268  112.621250 ms  345.664833 ms  233.043583 ms  ░░░░░░░░▒▒▒▒▒▓░░░░░░░░░░░░░░░░░░░░░░
         askpass  112.712458 ms  407.500875 ms  294.788417 ms  ░░░░░░░░▒▒▒▒▒▒▓▓▓▓▓▓░░░░░░░░░░░░░░░░
ansi_escape_code  112.821166 ms  367.897083 ms  255.075917 ms  ░░░░░░░░▒▒▒▒▒▒▓▓▓░░░░░░░░░░░░░░░░░░░
           guise  113.221791 ms  437.905958 ms  324.684167 ms  ░░░░░░░░▒▒▒▒▒▒▒▓▓▓▓▓▓▓▓░░░░░░░░░░░░░
         silicon  113.535833 ms  442.748500 ms  329.212667 ms  ░░░░░░░░▒▒▒▒▒▒▒▒▓▓▓▓▓▓▓▓░░░░░░░░░░░░
example-standard  113.641666 ms  429.180833 ms  315.539167 ms  ░░░░░░░░▒▒▒▒▒▒▒▒▒▓▓▓▓▓▓▓░░░░░░░░░░░░
      error-test  113.757500 ms  375.197041 ms  261.439541 ms  ░░░░░░░░▒▒▒▒▒▒▒▒▒▓▓▓░░░░░░░░░░░░░░░░
          butler  113.934083 ms  434.392291 ms  320.458208 ms  ░░░░░░░░▒▒▒▒▒▒▒▒▒▒▓▓▓▓▓▓▓░░░░░░░░░░░
      deno-cache  114.026541 ms  409.781833 ms  295.755292 ms  ░░░░░░░░▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓▓▓░░░░░░░░░░░
denops-benchmark  114.243291 ms  423.969625 ms  309.726334 ms  ░░░░░░░░▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓▓▓░░░░░░░░░░
      ai-example  114.351750 ms  452.573083 ms  338.221333 ms  ░░░░░░░░▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓▓▓▓▓▓░░░░░░░
       skkeleton  114.539791 ms  435.434791 ms  320.895000 ms  ░░░░░░░░▒▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓▓▓▓░░░░░░░░
             gin  114.807708 ms  472.316833 ms  357.509125 ms  ░░░░░░░░▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓▓▓▓▓▓▓░░░░
    fuzzy-motion  115.327333 ms  447.318458 ms  331.991125 ms  ░░░░░░░░▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓▓▓▓▓░░░░░
───────────────────────────────────────────────────────────────────────────────────────────────────

```

#### Massive

##### Local Server

```
───────────────────────────────────────────────────────────────────────────────────────────────────
                             Name         Start             End        Duration
───────────────────────────────────────────────────────────────────────────────────────────────────
             DenopsProcessStarted  10.171542 ms    10.171542 ms                  ▓░░░░░░░░░░░░░░░░░
                         VimEnter  10.194208 ms    10.194208 ms                  ▓░░░░░░░░░░░░░░░░░
                      DenopsReady  81.172375 ms    81.172375 ms                  ░▓░░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-42  81.339042 ms  1131.242792 ms  1049.903750 ms  ░▒▓░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-43  81.447125 ms  1134.376750 ms  1052.929625 ms  ░▒▓░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-44  81.532792 ms  1134.213792 ms  1052.681000 ms  ░▒▓░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-45  81.611583 ms  1137.059917 ms  1055.448334 ms  ░▒▓░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-46  81.701167 ms  1134.905917 ms  1053.204750 ms  ░▒▓░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-47  81.789375 ms  1135.390458 ms  1053.601083 ms  ░▒▓░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-48  81.854500 ms  1136.747375 ms  1054.892875 ms  ░▒▓░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-49  81.946000 ms  1134.726292 ms  1052.780292 ms  ░▒▓░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-70  82.021833 ms  1134.566625 ms  1052.544792 ms  ░▒▓░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-71  82.104292 ms  1136.273125 ms  1054.168833 ms  ░▒▓░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-72  82.205542 ms  1136.103625 ms  1053.898083 ms  ░▒▓░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-73  82.303208 ms  1137.956375 ms  1055.653167 ms  ░▒▓░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-74  82.386333 ms  1135.824833 ms  1053.438500 ms  ░▒▓░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-75  82.469542 ms  1136.476625 ms  1054.007083 ms  ░▒▒▓░░░░░░░░░░░░░░
 denops-massive-plugins-tester-76  82.541375 ms  1137.649292 ms  1055.107917 ms  ░▒▒▓░░░░░░░░░░░░░░
 denops-massive-plugins-tester-20  82.609667 ms  1135.673917 ms  1053.064250 ms  ░▒▒▓░░░░░░░░░░░░░░
 denops-massive-plugins-tester-21  82.695333 ms  1136.889333 ms  1054.194000 ms  ░▒▒▓░░░░░░░░░░░░░░
 denops-massive-plugins-tester-22  82.769833 ms  1135.087625 ms  1052.317792 ms  ░▒▒▓░░░░░░░░░░░░░░
 denops-massive-plugins-tester-23  82.836208 ms  1135.209792 ms  1052.373584 ms  ░▒▒▓░░░░░░░░░░░░░░
 denops-massive-plugins-tester-24  82.995042 ms  1135.521542 ms  1052.526500 ms  ░▒▒▓░░░░░░░░░░░░░░
 denops-massive-plugins-tester-25  83.080333 ms  1136.596875 ms  1053.516542 ms  ░▒▒▒▓░░░░░░░░░░░░░
 denops-massive-plugins-tester-26  83.161667 ms  1137.808792 ms  1054.647125 ms  ░▒▒▒▓░░░░░░░░░░░░░
 denops-massive-plugins-tester-27  83.240917 ms  1135.971750 ms  1052.730833 ms  ░▒▒▒▓░░░░░░░░░░░░░
 denops-massive-plugins-tester-28  83.318542 ms  1138.085292 ms  1054.766750 ms  ░▒▒▒▓░░░░░░░░░░░░░
 denops-massive-plugins-tester-29  83.388458 ms  1137.384792 ms  1053.996334 ms  ░▒▒▒▓░░░░░░░░░░░░░
 denops-massive-plugins-tester-78  83.475208 ms  1137.494833 ms  1054.019625 ms  ░▒▒▒▓░░░░░░░░░░░░░
 denops-massive-plugins-tester-79  83.551458 ms  1137.216292 ms  1053.664834 ms  ░▒▒▒▓░░░░░░░░░░░░░
 denops-massive-plugins-tester-98  83.673708 ms  1139.023917 ms  1055.350209 ms  ░▒▒▒▒▓░░░░░░░░░░░░
 denops-massive-plugins-tester-50  83.766125 ms  1138.590250 ms  1054.824125 ms  ░▒▒▒▒▓░░░░░░░░░░░░
 denops-massive-plugins-tester-51  83.876708 ms  1138.243000 ms  1054.366292 ms  ░▒▒▒▒▓░░░░░░░░░░░░
 denops-massive-plugins-tester-52  83.950708 ms  1139.411417 ms  1055.460709 ms  ░▒▒▒▒▓░░░░░░░░░░░░
 denops-massive-plugins-tester-53  84.066500 ms  1139.823250 ms  1055.756750 ms  ░▒▒▒▒▓░░░░░░░░░░░░
 denops-massive-plugins-tester-54  84.159458 ms  1139.547000 ms  1055.387542 ms  ░▒▒▒▒▓░░░░░░░░░░░░
 denops-massive-plugins-tester-55  84.236708 ms  1140.115125 ms  1055.878417 ms  ░▒▒▒▒▓░░░░░░░░░░░░
 denops-massive-plugins-tester-56  84.329625 ms  1143.352917 ms  1059.023292 ms  ░▒▒▒▒▒▓░░░░░░░░░░░
 denops-massive-plugins-tester-57  84.417000 ms  1140.555375 ms  1056.138375 ms  ░▒▒▒▒▒▓░░░░░░░░░░░
 denops-massive-plugins-tester-58  84.489750 ms  1139.703667 ms  1055.213917 ms  ░▒▒▒▒▒▓░░░░░░░░░░░
 denops-massive-plugins-tester-59  84.574333 ms  1138.419333 ms  1053.845000 ms  ░▒▒▒▒▒▓░░░░░░░░░░░
 denops-massive-plugins-tester-99  84.658667 ms  1143.785208 ms  1059.126541 ms  ░▒▒▒▒▒▓░░░░░░░░░░░
 denops-massive-plugins-tester-88  84.730958 ms  1146.511375 ms  1061.780417 ms  ░▒▒▒▒▒▓░░░░░░░░░░░
 denops-massive-plugins-tester-77  84.815375 ms  1138.710167 ms  1053.894792 ms  ░▒▒▒▒▒▓░░░░░░░░░░░
 denops-massive-plugins-tester-80  84.899500 ms  1139.274958 ms  1054.375458 ms  ░▒▒▒▒▒▒▓░░░░░░░░░░
 denops-massive-plugins-tester-81  84.973875 ms  1140.286958 ms  1055.313083 ms  ░▒▒▒▒▒▒▓░░░░░░░░░░
 denops-massive-plugins-tester-82  85.064667 ms  1139.172833 ms  1054.108166 ms  ░▒▒▒▒▒▒▓░░░░░░░░░░
 denops-massive-plugins-tester-83  85.149042 ms  1142.467875 ms  1057.318833 ms  ░▒▒▒▒▒▒▓░░░░░░░░░░
 denops-massive-plugins-tester-84  85.221125 ms  1139.986167 ms  1054.765042 ms  ░▒▒▒▒▒▒▓░░░░░░░░░░
 denops-massive-plugins-tester-85  85.306500 ms  1138.859083 ms  1053.552583 ms  ░▒▒▒▒▒▒▓░░░░░░░░░░
 denops-massive-plugins-tester-86  85.392208 ms  1140.439375 ms  1055.047167 ms  ░▒▒▒▒▒▒▒▓░░░░░░░░░
 denops-massive-plugins-tester-30  85.465250 ms  1141.021792 ms  1055.556542 ms  ░▒▒▒▒▒▒▒▓░░░░░░░░░
 denops-massive-plugins-tester-31  85.549833 ms  1161.081542 ms  1075.531709 ms  ░▒▒▒▒▒▒▒▓░░░░░░░░░
 denops-massive-plugins-tester-32  85.634792 ms  1146.908917 ms  1061.274125 ms  ░▒▒▒▒▒▒▒▓░░░░░░░░░
 denops-massive-plugins-tester-33  85.707208 ms  1141.604000 ms  1055.896792 ms  ░▒▒▒▒▒▒▒▓░░░░░░░░░
 denops-massive-plugins-tester-34  85.791333 ms  1142.859292 ms  1057.067959 ms  ░▒▒▒▒▒▒▒▓░░░░░░░░░
 denops-massive-plugins-tester-35  85.890375 ms  1155.053500 ms  1069.163125 ms  ░▒▒▒▒▒▒▒▓░░░░░░░░░
 denops-massive-plugins-tester-36  85.972875 ms  1145.650208 ms  1059.677333 ms  ░▒▒▒▒▒▒▒▒▓░░░░░░░░
 denops-massive-plugins-tester-37  86.060875 ms  1159.174417 ms  1073.113542 ms  ░▒▒▒▒▒▒▒▒▓░░░░░░░░
 denops-massive-plugins-tester-38  86.151625 ms  1142.046417 ms  1055.894792 ms  ░▒▒▒▒▒▒▒▒▓░░░░░░░░
 denops-massive-plugins-tester-39  86.227875 ms  1148.468792 ms  1062.240917 ms  ░▒▒▒▒▒▒▒▒▓░░░░░░░░
 denops-massive-plugins-tester-89  86.314708 ms  1144.113958 ms  1057.799250 ms  ░▒▒▒▒▒▒▒▒▓░░░░░░░░
 denops-massive-plugins-tester-87  86.405500 ms  1144.522167 ms  1058.116667 ms  ░▒▒▒▒▒▒▒▒▓░░░░░░░░
  denops-massive-plugins-tester-1  86.480667 ms  1145.071000 ms  1058.590333 ms  ░▒▒▒▒▒▒▒▒▓░░░░░░░░
  denops-massive-plugins-tester-2  86.567917 ms  1148.952625 ms  1062.384708 ms  ░▒▒▒▒▒▒▒▒▒▓░░░░░░░
  denops-massive-plugins-tester-3  86.654750 ms  1156.418375 ms  1069.763625 ms  ░▒▒▒▒▒▒▒▒▒▓░░░░░░░
  denops-massive-plugins-tester-4  86.734208 ms  1147.406542 ms  1060.672334 ms  ░▒▒▒▒▒▒▒▒▒▓░░░░░░░
  denops-massive-plugins-tester-5  86.819958 ms  1157.254542 ms  1070.434584 ms  ░▒▒▒▒▒▒▒▒▒▓░░░░░░░
  denops-massive-plugins-tester-6  86.908708 ms  1146.038875 ms  1059.130167 ms  ░▒▒▒▒▒▒▒▒▒▓░░░░░░░
  denops-massive-plugins-tester-7  86.983750 ms  1148.023417 ms  1061.039667 ms  ░▒▒▒▒▒▒▒▒▒▓░░░░░░░
  denops-massive-plugins-tester-8  87.074500 ms  1149.949875 ms  1062.875375 ms  ░▒▒▒▒▒▒▒▒▒▒▓░░░░░░
  denops-massive-plugins-tester-9  87.163625 ms  1156.796542 ms  1069.632917 ms  ░▒▒▒▒▒▒▒▒▒▒▓░░░░░░
 denops-massive-plugins-tester-60  87.240875 ms  1163.035958 ms  1075.795083 ms  ░▒▒▒▒▒▒▒▒▒▒▓░░░░░░
 denops-massive-plugins-tester-61  87.329000 ms  1166.498417 ms  1079.169417 ms  ░▒▒▒▒▒▒▒▒▒▒▓░░░░░░
 denops-massive-plugins-tester-62  87.415333 ms  1151.499333 ms  1064.084000 ms  ░▒▒▒▒▒▒▒▒▒▒▓░░░░░░
 denops-massive-plugins-tester-63  87.490875 ms  1157.768792 ms  1070.277917 ms  ░▒▒▒▒▒▒▒▒▒▒▓░░░░░░
 denops-massive-plugins-tester-64  87.580208 ms  1150.406833 ms  1062.826625 ms  ░▒▒▒▒▒▒▒▒▒▒▓░░░░░░
 denops-massive-plugins-tester-65  87.668042 ms  1152.375042 ms  1064.707000 ms  ░▒▒▒▒▒▒▒▒▒▒▒▓░░░░░
 denops-massive-plugins-tester-66  87.742833 ms  1151.046500 ms  1063.303667 ms  ░▒▒▒▒▒▒▒▒▒▒▒▓░░░░░
 denops-massive-plugins-tester-10  87.829292 ms  1155.899958 ms  1068.070666 ms  ░▒▒▒▒▒▒▒▒▒▒▒▓░░░░░
 denops-massive-plugins-tester-11  87.917000 ms  1153.264333 ms  1065.347333 ms  ░▒▒▒▒▒▒▒▒▒▒▒▓░░░░░
 denops-massive-plugins-tester-12  87.991833 ms  1155.469833 ms  1067.478000 ms  ░▒▒▒▒▒▒▒▒▒▒▒▓░░░░░
 denops-massive-plugins-tester-13  88.077917 ms  1159.582458 ms  1071.504541 ms  ░▒▒▒▒▒▒▒▒▒▒▒▓░░░░░
 denops-massive-plugins-tester-14  88.168833 ms  1154.168958 ms  1066.000125 ms  ░▒▒▒▒▒▒▒▒▒▒▒▒▓░░░░
 denops-massive-plugins-tester-15  88.246792 ms  1161.450417 ms  1073.203625 ms  ░▒▒▒▒▒▒▒▒▒▒▒▒▓░░░░
 denops-massive-plugins-tester-16  88.335208 ms  1165.484625 ms  1077.149417 ms  ░▒▒▒▒▒▒▒▒▒▒▒▒▓░░░░
 denops-massive-plugins-tester-17  88.424000 ms  1158.244292 ms  1069.820292 ms  ░▒▒▒▒▒▒▒▒▒▒▒▒▓░░░░
 denops-massive-plugins-tester-18  88.501000 ms  1160.120792 ms  1071.619792 ms  ░▒▒▒▒▒▒▒▒▒▒▒▒▓░░░░
 denops-massive-plugins-tester-19  88.586667 ms  1158.682833 ms  1070.096166 ms  ░▒▒▒▒▒▒▒▒▒▒▒▒▓░░░░
denops-massive-plugins-tester-100  88.673583 ms  1162.637375 ms  1073.963792 ms  ░▒▒▒▒▒▒▒▒▒▒▒▒▓░░░░
 denops-massive-plugins-tester-68  88.748958 ms  1166.955792 ms  1078.206834 ms  ░▒▒▒▒▒▒▒▒▒▒▒▒▒▓░░░
 denops-massive-plugins-tester-69  88.834875 ms  1160.515875 ms  1071.681000 ms  ░▒▒▒▒▒▒▒▒▒▒▒▒▒▓░░░
 denops-massive-plugins-tester-67  88.921292 ms  1149.538917 ms  1060.617625 ms  ░▒▒▒▒▒▒▒▒▒▒▒▒▒▓░░░
 denops-massive-plugins-tester-97  88.995500 ms  1151.860250 ms  1062.864750 ms  ░▒▒▒▒▒▒▒▒▒▒▒▒▒▓░░░
 denops-massive-plugins-tester-90  89.083958 ms  1152.895875 ms  1063.811917 ms  ░▒▒▒▒▒▒▒▒▒▒▒▒▒▓░░░
 denops-massive-plugins-tester-91  89.170625 ms  1153.782792 ms  1064.612167 ms  ░▒▒▒▒▒▒▒▒▒▒▒▒▒▓░░░
 denops-massive-plugins-tester-92  89.245500 ms  1163.580417 ms  1074.334917 ms  ░▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓░░
 denops-massive-plugins-tester-93  89.332208 ms  1154.649583 ms  1065.317375 ms  ░▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓░░
 denops-massive-plugins-tester-94  89.419375 ms  1164.085375 ms  1074.666000 ms  ░▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓░░
 denops-massive-plugins-tester-95  89.493292 ms  1165.997500 ms  1076.504208 ms  ░▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓░░
 denops-massive-plugins-tester-96  89.582833 ms  1164.989042 ms  1075.406209 ms  ░▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓░░
 denops-massive-plugins-tester-40  89.670583 ms  1164.478708 ms  1074.808125 ms  ░▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓░░
 denops-massive-plugins-tester-41  89.744958 ms  1162.102958 ms  1072.358000 ms  ░▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓░
───────────────────────────────────────────────────────────────────────────────────────────────────
```

##### Shared Server

```
───────────────────────────────────────────────────────────────────────────────────────────────────
                             Name         Start             End        Duration
───────────────────────────────────────────────────────────────────────────────────────────────────
                         VimEnter   9.545125 ms     9.545125 ms                  ▓░░░░░░░░░░░░░░░░░
                      DenopsReady  26.108459 ms    26.108459 ms                  ▓░░░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-42  26.224500 ms  1161.055167 ms  1134.830667 ms  ▒▓░░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-43  26.317709 ms  1188.878000 ms  1162.560291 ms  ▒▓░░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-44  26.424834 ms  1165.983000 ms  1139.558166 ms  ▒▓░░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-45  26.511417 ms  1133.459792 ms  1106.948375 ms  ▒▓░░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-46  26.613459 ms  1138.220584 ms  1111.607125 ms  ▒▓░░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-47  26.697917 ms  1147.332584 ms  1120.634667 ms  ▒▓░░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-48  26.797250 ms  1143.230709 ms  1116.433459 ms  ▒▓░░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-49  26.881917 ms  1178.255334 ms  1151.373417 ms  ▒▓░░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-70  26.979375 ms  1199.780375 ms  1172.801000 ms  ▒▓░░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-71  27.065209 ms  1173.960709 ms  1146.895500 ms  ▒▓░░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-72  30.812125 ms  1181.559167 ms  1150.747042 ms  ▒▓░░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-73  31.132959 ms  1192.499875 ms  1161.366916 ms  ▒▓░░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-74  31.690334 ms  1245.470542 ms  1213.780208 ms  ▒▓░░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-75  31.789125 ms  1152.251875 ms  1120.462750 ms  ▒▓░░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-76  31.897792 ms  1214.740250 ms  1182.842458 ms  ▒▒▓░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-20  32.445750 ms  1170.111542 ms  1137.665792 ms  ▒▒▓░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-21  32.547667 ms  1196.172750 ms  1163.625083 ms  ▒▒▓░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-22  32.642167 ms  1185.254334 ms  1152.612167 ms  ▒▒▓░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-23  33.062500 ms  1238.135875 ms  1205.073375 ms  ▒▒▓░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-24  33.153709 ms  1229.982625 ms  1196.828916 ms  ▒▒▓░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-25  33.447459 ms  1293.805209 ms  1260.357750 ms  ▒▒▓░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-26  35.606584 ms  1233.858167 ms  1198.251583 ms  ▒▒▓░░░░░░░░░░░░░░░
 denops-massive-plugins-tester-27  35.738917 ms  1304.476125 ms  1268.737208 ms  ▒▒▓▓░░░░░░░░░░░░░░
 denops-massive-plugins-tester-28  35.833750 ms  1275.407084 ms  1239.573334 ms  ▒▒▒▓░░░░░░░░░░░░░░
 denops-massive-plugins-tester-29  36.214500 ms  1203.941500 ms  1167.727000 ms  ▒▒▒▓░░░░░░░░░░░░░░
 denops-massive-plugins-tester-78  36.585167 ms  1207.182250 ms  1170.597083 ms  ▒▒▒▓░░░░░░░░░░░░░░
 denops-massive-plugins-tester-79  36.683834 ms  1225.736625 ms  1189.052791 ms  ▒▒▒▓░░░░░░░░░░░░░░
 denops-massive-plugins-tester-98  36.775459 ms  1256.620042 ms  1219.844583 ms  ▒▒▒▓░░░░░░░░░░░░░░
 denops-massive-plugins-tester-50  36.888542 ms  1218.403625 ms  1181.515083 ms  ▒▒▒▓░░░░░░░░░░░░░░
 denops-massive-plugins-tester-51  36.970042 ms  1210.948084 ms  1173.978042 ms  ▒▒▒▓░░░░░░░░░░░░░░
 denops-massive-plugins-tester-52  37.063250 ms  1409.439584 ms  1372.376334 ms  ▒▒▒▓▓▓░░░░░░░░░░░░
 denops-massive-plugins-tester-53  37.153542 ms  1222.029459 ms  1184.875917 ms  ▒▒▒▒▓░░░░░░░░░░░░░
 denops-massive-plugins-tester-54  37.249375 ms  1264.240084 ms  1226.990709 ms  ▒▒▒▒▓░░░░░░░░░░░░░
 denops-massive-plugins-tester-55  37.350750 ms  1241.698250 ms  1204.347500 ms  ▒▒▒▒▓░░░░░░░░░░░░░
 denops-massive-plugins-tester-56  37.432625 ms  1405.344959 ms  1367.912334 ms  ▒▒▒▒▓▓▓░░░░░░░░░░░
 denops-massive-plugins-tester-57  37.575125 ms  1261.869209 ms  1224.294084 ms  ▒▒▒▒▓░░░░░░░░░░░░░
 denops-massive-plugins-tester-58  37.683625 ms  1445.099375 ms  1407.415750 ms  ▒▒▒▒▓▓▓░░░░░░░░░░░
 denops-massive-plugins-tester-59  37.788125 ms  1267.927542 ms  1230.139417 ms  ▒▒▒▒▓░░░░░░░░░░░░░
 denops-massive-plugins-tester-99  37.900917 ms  1297.384042 ms  1259.483125 ms  ▒▒▒▒▓▓░░░░░░░░░░░░
 denops-massive-plugins-tester-88  38.008334 ms  1301.021167 ms  1263.012833 ms  ▒▒▒▒▒▓▓░░░░░░░░░░░
 denops-massive-plugins-tester-77  38.104542 ms  1249.583167 ms  1211.478625 ms  ▒▒▒▒▒▓░░░░░░░░░░░░
 denops-massive-plugins-tester-80  38.195875 ms  1253.114125 ms  1214.918250 ms  ▒▒▒▒▒▓░░░░░░░░░░░░
 denops-massive-plugins-tester-81  38.290625 ms  1459.644042 ms  1421.353417 ms  ▒▒▒▒▒▓▓▓░░░░░░░░░░
 denops-massive-plugins-tester-82  38.371917 ms  1427.159917 ms  1388.788000 ms  ▒▒▒▒▒▓▓▓░░░░░░░░░░
 denops-massive-plugins-tester-83  38.475959 ms  1282.793292 ms  1244.317333 ms  ▒▒▒▒▒▓░░░░░░░░░░░░
 denops-massive-plugins-tester-84  38.574125 ms  1279.272875 ms  1240.698750 ms  ▒▒▒▒▒▓░░░░░░░░░░░░
 denops-massive-plugins-tester-85  38.671792 ms  1456.201125 ms  1417.529333 ms  ▒▒▒▒▒▓▓▓░░░░░░░░░░
 denops-massive-plugins-tester-86  38.757417 ms  1289.952667 ms  1251.195250 ms  ▒▒▒▒▒▒▓░░░░░░░░░░░
 denops-massive-plugins-tester-30  38.846167 ms  1271.647084 ms  1232.800917 ms  ▒▒▒▒▒▒▓░░░░░░░░░░░
 denops-massive-plugins-tester-31  38.929834 ms  1286.487209 ms  1247.557375 ms  ▒▒▒▒▒▒▓░░░░░░░░░░░
 denops-massive-plugins-tester-32  39.023584 ms  1315.317750 ms  1276.294166 ms  ▒▒▒▒▒▒▓▓░░░░░░░░░░
 denops-massive-plugins-tester-33  39.106334 ms  1330.150292 ms  1291.043958 ms  ▒▒▒▒▒▒▓▓░░░░░░░░░░
 denops-massive-plugins-tester-34  39.197417 ms  1311.667459 ms  1272.470042 ms  ▒▒▒▒▒▒▓▓░░░░░░░░░░
 denops-massive-plugins-tester-35  39.279834 ms  1308.303042 ms  1269.023208 ms  ▒▒▒▒▒▒▓▓░░░░░░░░░░
 denops-massive-plugins-tester-36  39.371250 ms  1368.761792 ms  1329.390542 ms  ▒▒▒▒▒▒▓▓░░░░░░░░░░
 denops-massive-plugins-tester-37  39.453959 ms  1333.910792 ms  1294.456833 ms  ▒▒▒▒▒▒▒▓▓░░░░░░░░░
 denops-massive-plugins-tester-38  39.549875 ms  1448.767584 ms  1409.217709 ms  ▒▒▒▒▒▒▒▓▓▓░░░░░░░░
 denops-massive-plugins-tester-39  39.642334 ms  1383.659334 ms  1344.017000 ms  ▒▒▒▒▒▒▒▓▓▓░░░░░░░░
 denops-massive-plugins-tester-89  39.733125 ms  1379.786917 ms  1340.053792 ms  ▒▒▒▒▒▒▒▓▓▓░░░░░░░░
 denops-massive-plugins-tester-87  39.816542 ms  1489.002959 ms  1449.186417 ms  ▒▒▒▒▒▒▒▓▓▓▓░░░░░░░
  denops-massive-plugins-tester-1  39.912292 ms  1318.990084 ms  1279.077792 ms  ▒▒▒▒▒▒▒▓▓░░░░░░░░░
  denops-massive-plugins-tester-2  40.003709 ms  1337.607250 ms  1297.603541 ms  ▒▒▒▒▒▒▒▓▓░░░░░░░░░
  denops-massive-plugins-tester-3  40.108459 ms  1481.958584 ms  1441.850125 ms  ▒▒▒▒▒▒▒▓▓▓▓░░░░░░░
  denops-massive-plugins-tester-4  40.198709 ms  1463.313750 ms  1423.115041 ms  ▒▒▒▒▒▒▒▓▓▓░░░░░░░░
  denops-massive-plugins-tester-5  40.302875 ms  1466.944625 ms  1426.641750 ms  ▒▒▒▒▒▒▒▒▓▓▓░░░░░░░
  denops-massive-plugins-tester-6  40.394625 ms  1344.935084 ms  1304.540459 ms  ▒▒▒▒▒▒▒▒▓▓░░░░░░░░
  denops-massive-plugins-tester-7  40.499125 ms  1478.322000 ms  1437.822875 ms  ▒▒▒▒▒▒▒▒▓▓▓▓░░░░░░
  denops-massive-plugins-tester-8  40.590042 ms  1430.688709 ms  1390.098667 ms  ▒▒▒▒▒▒▒▒▓▓▓░░░░░░░
  denops-massive-plugins-tester-9  40.694000 ms  1512.197000 ms  1471.503000 ms  ▒▒▒▒▒▒▒▒▓▓▓▓░░░░░░
 denops-massive-plugins-tester-60  41.347959 ms  1508.567542 ms  1467.219583 ms  ▒▒▒▒▒▒▒▒▓▓▓▓░░░░░░
 denops-massive-plugins-tester-61  41.467792 ms  1394.404250 ms  1352.936458 ms  ▒▒▒▒▒▒▒▒▓▓▓░░░░░░░
 denops-massive-plugins-tester-62  41.574834 ms  1419.847959 ms  1378.273125 ms  ▒▒▒▒▒▒▒▒▓▓▓░░░░░░░
 denops-massive-plugins-tester-63  41.667250 ms  1352.123584 ms  1310.456334 ms  ▒▒▒▒▒▒▒▒▒▓▓░░░░░░░
 denops-massive-plugins-tester-64  41.754792 ms  1416.139584 ms  1374.384792 ms  ▒▒▒▒▒▒▒▒▒▓▓▓░░░░░░
 denops-massive-plugins-tester-65  41.855209 ms  1423.397750 ms  1381.542541 ms  ▒▒▒▒▒▒▒▒▒▓▓▓░░░░░░
 denops-massive-plugins-tester-66  41.939084 ms  1372.516250 ms  1330.577166 ms  ▒▒▒▒▒▒▒▒▒▓▓░░░░░░░
 denops-massive-plugins-tester-10  42.050584 ms  1376.206375 ms  1334.155791 ms  ▒▒▒▒▒▒▒▒▒▓▓░░░░░░░
 denops-massive-plugins-tester-11  42.142834 ms  1437.884750 ms  1395.741916 ms  ▒▒▒▒▒▒▒▒▒▓▓▓░░░░░░
 denops-massive-plugins-tester-12  42.247875 ms  1398.073375 ms  1355.825500 ms  ▒▒▒▒▒▒▒▒▒▓▓▓░░░░░░
 denops-massive-plugins-tester-13  42.339292 ms  1500.466250 ms  1458.126958 ms  ▒▒▒▒▒▒▒▒▒▓▓▓▓░░░░░
 denops-massive-plugins-tester-14  42.442334 ms  1341.215542 ms  1298.773208 ms  ▒▒▒▒▒▒▒▒▒▒▓▓░░░░░░
 denops-massive-plugins-tester-15  42.544709 ms  1496.182000 ms  1453.637291 ms  ▒▒▒▒▒▒▒▒▒▒▓▓▓▓░░░░
 denops-massive-plugins-tester-16  42.667709 ms  1434.453750 ms  1391.786041 ms  ▒▒▒▒▒▒▒▒▒▒▓▓▓░░░░░
 denops-massive-plugins-tester-17  42.760959 ms  1326.733667 ms  1283.972708 ms  ▒▒▒▒▒▒▒▒▒▒▓▓░░░░░░
 denops-massive-plugins-tester-18  42.866584 ms  1322.793792 ms  1279.927208 ms  ▒▒▒▒▒▒▒▒▒▒▓▓░░░░░░
 denops-massive-plugins-tester-19  42.961250 ms  1360.341292 ms  1317.380042 ms  ▒▒▒▒▒▒▒▒▒▒▓▓░░░░░░
denops-massive-plugins-tester-100  43.130750 ms  1474.444084 ms  1431.313334 ms  ▒▒▒▒▒▒▒▒▒▒▓▓▓▓░░░░
 denops-massive-plugins-tester-68  43.240750 ms  1470.765834 ms  1427.525084 ms  ▒▒▒▒▒▒▒▒▒▒▓▓▓▓░░░░
 denops-massive-plugins-tester-69  43.345167 ms  1504.703959 ms  1461.358792 ms  ▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓░░░
 denops-massive-plugins-tester-67  43.432792 ms  1493.522584 ms  1450.089792 ms  ▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓░░░
 denops-massive-plugins-tester-97  43.533042 ms  1348.511750 ms  1304.978708 ms  ▒▒▒▒▒▒▒▒▒▒▒▓▓░░░░░
 denops-massive-plugins-tester-90  43.618000 ms  1364.606209 ms  1320.988209 ms  ▒▒▒▒▒▒▒▒▒▒▒▓▓░░░░░
 denops-massive-plugins-tester-91  43.716625 ms  1452.512834 ms  1408.796209 ms  ▒▒▒▒▒▒▒▒▒▒▒▓▓▓░░░░
 denops-massive-plugins-tester-92  43.803750 ms  1485.271542 ms  1441.467792 ms  ▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓░░░
 denops-massive-plugins-tester-93  43.905209 ms  1402.545209 ms  1358.640000 ms  ▒▒▒▒▒▒▒▒▒▒▒▓▓▓░░░░
 denops-massive-plugins-tester-94  43.990292 ms  1356.049334 ms  1312.059042 ms  ▒▒▒▒▒▒▒▒▒▒▒▓▓░░░░░
 denops-massive-plugins-tester-95  44.090167 ms  1387.213334 ms  1343.123167 ms  ▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓░░░
 denops-massive-plugins-tester-96  44.174042 ms  1441.594167 ms  1397.420125 ms  ▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓░░░
 denops-massive-plugins-tester-40  44.271250 ms  1390.898667 ms  1346.627417 ms  ▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓░░░
 denops-massive-plugins-tester-41  44.356875 ms  1412.593917 ms  1368.237042 ms  ▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓░░░
───────────────────────────────────────────────────────────────────────────────────────────────────
```

### v6

#### Daily

##### Local Server

```
───────────────────────────────────────────────────────────────────────────────────────────────────
                Name          Start            End       Duration
───────────────────────────────────────────────────────────────────────────────────────────────────
DenopsProcessStarted   69.698667 ms   69.698667 ms                 ░░▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
            VimEnter   69.728834 ms   69.728834 ms                 ░░▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
         DenopsReady  189.698584 ms  189.698584 ms                 ░░░░░░░░▓░░░░░░░░░░░░░░░░░░░░░░░
                 ddu  263.042167 ms  678.957542 ms  415.915375 ms  ░░░░░░░░░░░▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░
     example-minimal  277.891792 ms  726.386042 ms  448.494250 ms  ░░░░░░░░░░░▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░
               debug  278.009417 ms  749.503792 ms  471.494375 ms  ░░░░░░░░░░░▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░
             kensaku  278.205792 ms  750.497542 ms  472.291750 ms  ░░░░░░░░░░░▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░
            issue268  403.748042 ms  750.638917 ms  346.890875 ms  ░░░░░░░░░░░░░░░░░▓▓▓▓▓▓▓▓▓▓▓▓▓▓░
          error-test  403.854417 ms  750.774292 ms  346.919875 ms  ░░░░░░░░░░░░░░░░░▓▓▓▓▓▓▓▓▓▓▓▓▓▓░
    example-standard  403.954417 ms  757.876250 ms  353.921833 ms  ░░░░░░░░░░░░░░░░░▓▓▓▓▓▓▓▓▓▓▓▓▓▓░
    ansi_escape_code  404.190792 ms  751.221000 ms  347.030208 ms  ░░░░░░░░░░░░░░░░░▓▓▓▓▓▓▓▓▓▓▓▓▓▓░
             askpass  404.322250 ms  758.008542 ms  353.686292 ms  ░░░░░░░░░░░░░░░░░▓▓▓▓▓▓▓▓▓▓▓▓▓▓░
               guise  404.466417 ms  757.595792 ms  353.129375 ms  ░░░░░░░░░░░░░░░░░▓▓▓▓▓▓▓▓▓▓▓▓▓▓░
          deno-cache  562.666417 ms  752.990834 ms  190.324417 ms  ░░░░░░░░░░░░░░░░░░░░░░░▓▓▓▓▓▓▓▓░
    denops-benchmark  562.792750 ms  753.110542 ms  190.317792 ms  ░░░░░░░░░░░░░░░░░░░░░░░▓▓▓▓▓▓▓▓░
              butler  562.985584 ms  753.238334 ms  190.252750 ms  ░░░░░░░░░░░░░░░░░░░░░░░▓▓▓▓▓▓▓▓░
          ai-example  622.122084 ms  753.363334 ms  131.241250 ms  ░░░░░░░░░░░░░░░░░░░░░░░░░░▓▓▓▓▓░
           skkeleton  678.643667 ms  756.429750 ms   77.786083 ms  ░░░░░░░░░░░░░░░░░░░░░░░░░░░░▓▓▓░
                 gin  726.146417 ms  754.324917 ms   28.178500 ms  ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░▓░
        fuzzy-motion  745.963584 ms  756.944709 ms   10.981125 ms  ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░▓
             silicon  750.351334 ms  754.770042 ms    4.418708 ms  ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░▓
───────────────────────────────────────────────────────────────────────────────────────────────────
```

##### Shared Server

```
───────────────────────────────────────────────────────────────────────────────────────────────────
            Name          Start            End       Duration
───────────────────────────────────────────────────────────────────────────────────────────────────
        VimEnter   65.597167 ms   65.597167 ms                 ░░░░▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
     DenopsReady  151.498375 ms  151.498375 ms                 ░░░░░░░░░▓░░░░░░░░░░░░░░░░░░░░░░░░░░
             ddu  208.612250 ms  259.562250 ms   50.950000 ms  ░░░░░░░░░░░░░▓▓▓░░░░░░░░░░░░░░░░░░░░
 example-minimal  215.979792 ms  277.943083 ms   61.963291 ms  ░░░░░░░░░░░░░░▓▓▓▓░░░░░░░░░░░░░░░░░░
         kensaku  227.647167 ms  292.110125 ms   64.462958 ms  ░░░░░░░░░░░░░░░▓▓▓▓░░░░░░░░░░░░░░░░░
           debug  231.486417 ms  317.386833 ms   85.900416 ms  ░░░░░░░░░░░░░░░▓▓▓▓▓░░░░░░░░░░░░░░░░
        issue268  234.910000 ms  339.035250 ms  104.125250 ms  ░░░░░░░░░░░░░░░▓▓▓▓▓▓░░░░░░░░░░░░░░░
         askpass  259.109417 ms  545.086417 ms  285.977000 ms  ░░░░░░░░░░░░░░░░░▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░
ansi_escape_code  277.816583 ms  379.209500 ms  101.392917 ms  ░░░░░░░░░░░░░░░░░░▓▓▓▓▓▓░░░░░░░░░░░░
           guise  291.994958 ms  544.317833 ms  252.322875 ms  ░░░░░░░░░░░░░░░░░░░▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░
example-standard  338.597792 ms  545.426667 ms  206.828875 ms  ░░░░░░░░░░░░░░░░░░░░░░▓▓▓▓▓▓▓▓▓▓▓▓▓░
      error-test  343.278500 ms  540.569208 ms  197.290708 ms  ░░░░░░░░░░░░░░░░░░░░░░▓▓▓▓▓▓▓▓▓▓▓▓▓░
          butler  361.219458 ms  541.130500 ms  179.911042 ms  ░░░░░░░░░░░░░░░░░░░░░░░▓▓▓▓▓▓▓▓▓▓▓░░
      deno-cache  366.912208 ms  541.255417 ms  174.343209 ms  ░░░░░░░░░░░░░░░░░░░░░░░░▓▓▓▓▓▓▓▓▓▓▓░
denops-benchmark  378.646875 ms  541.451625 ms  162.804750 ms  ░░░░░░░░░░░░░░░░░░░░░░░░▓▓▓▓▓▓▓▓▓▓░░
         silicon  428.235958 ms  541.595833 ms  113.359875 ms  ░░░░░░░░░░░░░░░░░░░░░░░░░░░░▓▓▓▓▓▓▓░
      ai-example  428.351500 ms  541.714792 ms  113.363292 ms  ░░░░░░░░░░░░░░░░░░░░░░░░░░░░▓▓▓▓▓▓▓░
       skkeleton  469.064333 ms  544.174875 ms   75.110542 ms  ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░▓▓▓▓░░
             gin  517.190542 ms  542.701417 ms   25.510875 ms  ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░▓░
    fuzzy-motion  539.023875 ms  544.945583 ms    5.921708 ms  ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░▓
───────────────────────────────────────────────────────────────────────────────────────────────────
```
#### Massive

##### Local Server

```
───────────────────────────────────────────────────────────────────────────────────────────────────
                             Name          Start            End      Duration
───────────────────────────────────────────────────────────────────────────────────────────────────
             DenopsProcessStarted   11.681000 ms   11.681000 ms                ░▓░░░░░░░░░░░░░░░░░░
                         VimEnter   11.699666 ms   11.699666 ms                ░▓░░░░░░░░░░░░░░░░░░
                      DenopsReady  100.484250 ms  100.484250 ms                ░░░░░░░░░░░▓░░░░░░░░
 denops-massive-plugins-tester-42  101.433708 ms  155.919250 ms  54.485542 ms  ░░░░░░░░░░░░▓▓▓▓▓▓░░
 denops-massive-plugins-tester-43  101.569125 ms  156.038000 ms  54.468875 ms  ░░░░░░░░░░░░▓▓▓▓▓▓░░
 denops-massive-plugins-tester-44  101.668666 ms  156.134416 ms  54.465750 ms  ░░░░░░░░░░░░▓▓▓▓▓▓░░
 denops-massive-plugins-tester-45  103.722791 ms  156.223750 ms  52.500959 ms  ░░░░░░░░░░░░▓▓▓▓▓▓░░
 denops-massive-plugins-tester-46  103.955625 ms  156.311250 ms  52.355625 ms  ░░░░░░░░░░░░▓▓▓▓▓▓░░
 denops-massive-plugins-tester-47  104.086458 ms  156.390166 ms  52.303708 ms  ░░░░░░░░░░░░▓▓▓▓▓▓░░
 denops-massive-plugins-tester-48  104.176375 ms  156.484958 ms  52.308583 ms  ░░░░░░░░░░░░▓▓▓▓▓▓░░
 denops-massive-plugins-tester-49  106.166375 ms  156.569833 ms  50.403458 ms  ░░░░░░░░░░░░▓▓▓▓▓▓░░
 denops-massive-plugins-tester-70  106.271500 ms  156.715583 ms  50.444083 ms  ░░░░░░░░░░░░▓▓▓▓▓▓░░
 denops-massive-plugins-tester-71  106.370208 ms  156.841708 ms  50.471500 ms  ░░░░░░░░░░░░▓▓▓▓▓▓░░
 denops-massive-plugins-tester-72  106.463416 ms  156.953625 ms  50.490209 ms  ░░░░░░░░░░░░▓▓▓▓▓▓░░
 denops-massive-plugins-tester-73  107.772916 ms  157.070291 ms  49.297375 ms  ░░░░░░░░░░░░▓▓▓▓▓░░░
 denops-massive-plugins-tester-74  107.864666 ms  157.159958 ms  49.295292 ms  ░░░░░░░░░░░░▓▓▓▓▓░░░
 denops-massive-plugins-tester-75  108.001500 ms  157.242541 ms  49.241041 ms  ░░░░░░░░░░░░▓▓▓▓▓░░░
 denops-massive-plugins-tester-76  109.858041 ms  157.324333 ms  47.466292 ms  ░░░░░░░░░░░░░▓▓▓▓▓░░
 denops-massive-plugins-tester-20  110.024250 ms  157.408250 ms  47.384000 ms  ░░░░░░░░░░░░░▓▓▓▓▓░░
 denops-massive-plugins-tester-21  110.106041 ms  157.489250 ms  47.383209 ms  ░░░░░░░░░░░░░▓▓▓▓▓░░
 denops-massive-plugins-tester-22  110.195000 ms  157.566666 ms  47.371666 ms  ░░░░░░░░░░░░░▓▓▓▓▓░░
 denops-massive-plugins-tester-23  112.450333 ms  157.694416 ms  45.244083 ms  ░░░░░░░░░░░░░▓▓▓▓▓░░
 denops-massive-plugins-tester-24  112.536375 ms  157.777250 ms  45.240875 ms  ░░░░░░░░░░░░░▓▓▓▓▓░░
 denops-massive-plugins-tester-25  112.667833 ms  157.873541 ms  45.205708 ms  ░░░░░░░░░░░░░▓▓▓▓▓░░
 denops-massive-plugins-tester-26  112.792500 ms  158.027083 ms  45.234583 ms  ░░░░░░░░░░░░░▓▓▓▓▓░░
 denops-massive-plugins-tester-27  115.607291 ms  158.149583 ms  42.542292 ms  ░░░░░░░░░░░░░▓▓▓▓▓░░
 denops-massive-plugins-tester-28  115.689583 ms  158.307458 ms  42.617875 ms  ░░░░░░░░░░░░░▓▓▓▓▓░░
 denops-massive-plugins-tester-29  115.773375 ms  158.412250 ms  42.638875 ms  ░░░░░░░░░░░░░▓▓▓▓▓░░
 denops-massive-plugins-tester-78  115.877458 ms  158.509541 ms  42.632083 ms  ░░░░░░░░░░░░░▓▓▓▓▓░░
 denops-massive-plugins-tester-79  115.982791 ms  158.650666 ms  42.667875 ms  ░░░░░░░░░░░░░▓▓▓▓▓░░
 denops-massive-plugins-tester-98  116.082083 ms  158.739916 ms  42.657833 ms  ░░░░░░░░░░░░░▓▓▓▓▓░░
 denops-massive-plugins-tester-50  117.769541 ms  158.830250 ms  41.060709 ms  ░░░░░░░░░░░░░░▓▓▓▓░░
 denops-massive-plugins-tester-51  117.850333 ms  158.911958 ms  41.061625 ms  ░░░░░░░░░░░░░░▓▓▓▓░░
 denops-massive-plugins-tester-52  117.979750 ms  159.003625 ms  41.023875 ms  ░░░░░░░░░░░░░░▓▓▓▓░░
 denops-massive-plugins-tester-53  118.060458 ms  159.120875 ms  41.060417 ms  ░░░░░░░░░░░░░░▓▓▓▓░░
 denops-massive-plugins-tester-54  118.856625 ms  159.215833 ms  40.359208 ms  ░░░░░░░░░░░░░░▓▓▓▓░░
 denops-massive-plugins-tester-55  118.941875 ms  159.344250 ms  40.402375 ms  ░░░░░░░░░░░░░░▓▓▓▓░░
 denops-massive-plugins-tester-56  119.882583 ms  159.433791 ms  39.551208 ms  ░░░░░░░░░░░░░░▓▓▓▓░░
 denops-massive-plugins-tester-57  119.968083 ms  159.520750 ms  39.552667 ms  ░░░░░░░░░░░░░░▓▓▓▓░░
 denops-massive-plugins-tester-58  120.976458 ms  159.622666 ms  38.646208 ms  ░░░░░░░░░░░░░░▓▓▓▓░░
 denops-massive-plugins-tester-59  121.065875 ms  159.706416 ms  38.640541 ms  ░░░░░░░░░░░░░░▓▓▓▓░░
 denops-massive-plugins-tester-99  121.594208 ms  159.819583 ms  38.225375 ms  ░░░░░░░░░░░░░░▓▓▓▓░░
 denops-massive-plugins-tester-88  122.563458 ms  159.925500 ms  37.362042 ms  ░░░░░░░░░░░░░░▓▓▓▓░░
 denops-massive-plugins-tester-77  122.657833 ms  160.060916 ms  37.403083 ms  ░░░░░░░░░░░░░░▓▓▓▓░░
 denops-massive-plugins-tester-80  123.603000 ms  160.161208 ms  36.558208 ms  ░░░░░░░░░░░░░░▓▓▓▓░░
 denops-massive-plugins-tester-81  123.691958 ms  160.294333 ms  36.602375 ms  ░░░░░░░░░░░░░░▓▓▓▓░░
 denops-massive-plugins-tester-82  124.209750 ms  160.387041 ms  36.177291 ms  ░░░░░░░░░░░░░░▓▓▓▓░░
 denops-massive-plugins-tester-83  125.236958 ms  160.484875 ms  35.247917 ms  ░░░░░░░░░░░░░░▓▓▓▓░░
 denops-massive-plugins-tester-84  125.324208 ms  160.589291 ms  35.265083 ms  ░░░░░░░░░░░░░░▓▓▓▓░░
 denops-massive-plugins-tester-85  125.892250 ms  160.685791 ms  34.793541 ms  ░░░░░░░░░░░░░░░▓▓▓▓░
 denops-massive-plugins-tester-86  126.457250 ms  160.799958 ms  34.342708 ms  ░░░░░░░░░░░░░░░▓▓▓▓░
 denops-massive-plugins-tester-30  127.434333 ms  160.890166 ms  33.455833 ms  ░░░░░░░░░░░░░░░▓▓▓░░
 denops-massive-plugins-tester-31  127.529875 ms  161.009041 ms  33.479166 ms  ░░░░░░░░░░░░░░░▓▓▓░░
 denops-massive-plugins-tester-32  128.044458 ms  161.099958 ms  33.055500 ms  ░░░░░░░░░░░░░░░▓▓▓░░
 denops-massive-plugins-tester-33  129.002791 ms  161.260833 ms  32.258042 ms  ░░░░░░░░░░░░░░░▓▓▓░░
 denops-massive-plugins-tester-34  129.079666 ms  161.406666 ms  32.327000 ms  ░░░░░░░░░░░░░░░▓▓▓░░
 denops-massive-plugins-tester-35  129.565125 ms  161.511416 ms  31.946291 ms  ░░░░░░░░░░░░░░░▓▓▓░░
 denops-massive-plugins-tester-36  130.113166 ms  161.641333 ms  31.528167 ms  ░░░░░░░░░░░░░░░▓▓▓░░
 denops-massive-plugins-tester-37  130.705708 ms  161.729708 ms  31.024000 ms  ░░░░░░░░░░░░░░░▓▓▓░░
 denops-massive-plugins-tester-38  131.754583 ms  161.851791 ms  30.097208 ms  ░░░░░░░░░░░░░░░▓▓▓░░
 denops-massive-plugins-tester-39  131.841625 ms  161.955291 ms  30.113666 ms  ░░░░░░░░░░░░░░░▓▓▓░░
 denops-massive-plugins-tester-89  132.364458 ms  162.090708 ms  29.726250 ms  ░░░░░░░░░░░░░░░▓▓▓░░
 denops-massive-plugins-tester-87  133.384958 ms  162.180708 ms  28.795750 ms  ░░░░░░░░░░░░░░░▓▓▓░░
  denops-massive-plugins-tester-1  133.490458 ms  162.304375 ms  28.813917 ms  ░░░░░░░░░░░░░░░▓▓▓░░
  denops-massive-plugins-tester-2  134.451875 ms  162.440708 ms  27.988833 ms  ░░░░░░░░░░░░░░░░▓▓▓░
  denops-massive-plugins-tester-3  135.503208 ms  162.601666 ms  27.098458 ms  ░░░░░░░░░░░░░░░░▓▓▓░
  denops-massive-plugins-tester-4  135.589166 ms  162.721041 ms  27.131875 ms  ░░░░░░░░░░░░░░░░▓▓▓░
  denops-massive-plugins-tester-5  136.176708 ms  162.848750 ms  26.672042 ms  ░░░░░░░░░░░░░░░░▓▓▓░
  denops-massive-plugins-tester-6  138.213291 ms  162.957041 ms  24.743750 ms  ░░░░░░░░░░░░░░░░▓▓░░
  denops-massive-plugins-tester-7  138.321958 ms  163.091083 ms  24.769125 ms  ░░░░░░░░░░░░░░░░▓▓░░
  denops-massive-plugins-tester-8  138.414250 ms  163.204125 ms  24.789875 ms  ░░░░░░░░░░░░░░░░▓▓░░
  denops-massive-plugins-tester-9  138.544875 ms  163.330000 ms  24.785125 ms  ░░░░░░░░░░░░░░░░▓▓░░
 denops-massive-plugins-tester-60  138.903458 ms  163.443125 ms  24.539667 ms  ░░░░░░░░░░░░░░░░▓▓░░
 denops-massive-plugins-tester-61  139.887750 ms  163.588041 ms  23.700291 ms  ░░░░░░░░░░░░░░░░▓▓░░
 denops-massive-plugins-tester-62  139.965958 ms  163.682416 ms  23.716458 ms  ░░░░░░░░░░░░░░░░▓▓░░
 denops-massive-plugins-tester-63  140.538416 ms  163.812750 ms  23.274334 ms  ░░░░░░░░░░░░░░░░▓▓░░
 denops-massive-plugins-tester-64  141.593291 ms  163.907666 ms  22.314375 ms  ░░░░░░░░░░░░░░░░▓▓░░
 denops-massive-plugins-tester-65  141.685208 ms  164.041625 ms  22.356417 ms  ░░░░░░░░░░░░░░░░▓▓░░
 denops-massive-plugins-tester-66  142.251041 ms  164.143958 ms  21.892917 ms  ░░░░░░░░░░░░░░░░▓▓░░
 denops-massive-plugins-tester-10  143.244291 ms  164.313625 ms  21.069334 ms  ░░░░░░░░░░░░░░░░░▓▓░
 denops-massive-plugins-tester-11  143.334291 ms  164.442541 ms  21.108250 ms  ░░░░░░░░░░░░░░░░░▓▓░
 denops-massive-plugins-tester-12  143.852541 ms  164.646625 ms  20.794084 ms  ░░░░░░░░░░░░░░░░░▓▓░
 denops-massive-plugins-tester-13  144.405875 ms  164.833416 ms  20.427541 ms  ░░░░░░░░░░░░░░░░░▓▓░
 denops-massive-plugins-tester-14  144.954500 ms  164.982875 ms  20.028375 ms  ░░░░░░░░░░░░░░░░░▓▓░
 denops-massive-plugins-tester-15  145.938750 ms  165.143708 ms  19.204958 ms  ░░░░░░░░░░░░░░░░░▓▓░
 denops-massive-plugins-tester-16  146.033208 ms  165.333833 ms  19.300625 ms  ░░░░░░░░░░░░░░░░░▓▓░
 denops-massive-plugins-tester-17  146.637416 ms  165.449833 ms  18.812417 ms  ░░░░░░░░░░░░░░░░░▓▓░
 denops-massive-plugins-tester-18  147.291291 ms  165.641041 ms  18.349750 ms  ░░░░░░░░░░░░░░░░░▓▓░
 denops-massive-plugins-tester-19  148.321875 ms  165.835083 ms  17.513208 ms  ░░░░░░░░░░░░░░░░░▓▓░
denops-massive-plugins-tester-100  148.406708 ms  165.962041 ms  17.555333 ms  ░░░░░░░░░░░░░░░░░▓▓░
 denops-massive-plugins-tester-68  149.419083 ms  166.073625 ms  16.654542 ms  ░░░░░░░░░░░░░░░░░▓░░
 denops-massive-plugins-tester-69  149.518000 ms  166.199083 ms  16.681083 ms  ░░░░░░░░░░░░░░░░░▓░░
 denops-massive-plugins-tester-67  150.034541 ms  166.309166 ms  16.274625 ms  ░░░░░░░░░░░░░░░░░▓░░
 denops-massive-plugins-tester-97  151.021458 ms  166.452541 ms  15.431083 ms  ░░░░░░░░░░░░░░░░░░▓░
 denops-massive-plugins-tester-90  151.129750 ms  166.587666 ms  15.457916 ms  ░░░░░░░░░░░░░░░░░░▓░
 denops-massive-plugins-tester-91  151.645500 ms  166.723250 ms  15.077750 ms  ░░░░░░░░░░░░░░░░░░▓░
 denops-massive-plugins-tester-92  152.232541 ms  166.838000 ms  14.605459 ms  ░░░░░░░░░░░░░░░░░░▓░
 denops-massive-plugins-tester-93  152.771458 ms  166.967458 ms  14.196000 ms  ░░░░░░░░░░░░░░░░░░▓░
 denops-massive-plugins-tester-94  153.805916 ms  167.125833 ms  13.319917 ms  ░░░░░░░░░░░░░░░░░░▓░
 denops-massive-plugins-tester-95  153.891291 ms  167.257666 ms  13.366375 ms  ░░░░░░░░░░░░░░░░░░▓░
 denops-massive-plugins-tester-96  154.441083 ms  167.346041 ms  12.904958 ms  ░░░░░░░░░░░░░░░░░░▓░
 denops-massive-plugins-tester-40  155.418250 ms  167.458541 ms  12.040291 ms  ░░░░░░░░░░░░░░░░░░▓░
 denops-massive-plugins-tester-41  155.506041 ms  167.591375 ms  12.085334 ms  ░░░░░░░░░░░░░░░░░░▓░
───────────────────────────────────────────────────────────────────────────────────────────────────
```

##### Shared Server

```
───────────────────────────────────────────────────────────────────────────────────────────────────
                             Name          Start            End       Duration
───────────────────────────────────────────────────────────────────────────────────────────────────
                         VimEnter    9.541250 ms    9.541250 ms                 ▓░░░░░░░░░░░░░░░░░░
                      DenopsReady  120.971750 ms  120.971750 ms                 ░░░░▓░░░░░░░░░░░░░░
 denops-massive-plugins-tester-42  126.420333 ms  310.553916 ms  184.133583 ms  ░░░░░▓▓▓▓▓▓▓░░░░░░░
 denops-massive-plugins-tester-43  129.692875 ms  310.977166 ms  181.284291 ms  ░░░░░▓▓▓▓▓▓▓░░░░░░░
 denops-massive-plugins-tester-44  133.326125 ms  311.475708 ms  178.149583 ms  ░░░░░▓▓▓▓▓▓▓░░░░░░░
 denops-massive-plugins-tester-45  136.941333 ms  311.969291 ms  175.027958 ms  ░░░░░▓▓▓▓▓▓▓░░░░░░░
 denops-massive-plugins-tester-46  140.288875 ms  312.402250 ms  172.113375 ms  ░░░░░▓▓▓▓▓▓▓░░░░░░░
 denops-massive-plugins-tester-47  143.860583 ms  313.831583 ms  169.971000 ms  ░░░░░▓▓▓▓▓▓░░░░░░░░
 denops-massive-plugins-tester-48  147.668916 ms  317.094958 ms  169.426042 ms  ░░░░░░▓▓▓▓▓▓░░░░░░░
 denops-massive-plugins-tester-49  151.117625 ms  320.336291 ms  169.218666 ms  ░░░░░░▓▓▓▓▓▓░░░░░░░
 denops-massive-plugins-tester-70  154.767000 ms  324.399125 ms  169.632125 ms  ░░░░░░▓▓▓▓▓▓░░░░░░░
 denops-massive-plugins-tester-71  158.068333 ms  328.330708 ms  170.262375 ms  ░░░░░░▓▓▓▓▓▓░░░░░░░
 denops-massive-plugins-tester-72  161.358958 ms  332.164625 ms  170.805667 ms  ░░░░░░▓▓▓▓▓▓░░░░░░░
 denops-massive-plugins-tester-73  164.686583 ms  335.859791 ms  171.173208 ms  ░░░░░░▓▓▓▓▓▓▓░░░░░░
 denops-massive-plugins-tester-74  167.824875 ms  339.385458 ms  171.560583 ms  ░░░░░░▓▓▓▓▓▓▓░░░░░░
 denops-massive-plugins-tester-75  171.744666 ms  342.856125 ms  171.111459 ms  ░░░░░░░▓▓▓▓▓▓▓░░░░░
 denops-massive-plugins-tester-76  174.440833 ms  346.303333 ms  171.862500 ms  ░░░░░░░▓▓▓▓▓▓▓░░░░░
 denops-massive-plugins-tester-20  178.150166 ms  349.571375 ms  171.421209 ms  ░░░░░░░▓▓▓▓▓▓▓░░░░░
 denops-massive-plugins-tester-21  180.853333 ms  353.304791 ms  172.451458 ms  ░░░░░░░▓▓▓▓▓▓▓░░░░░
 denops-massive-plugins-tester-22  184.367791 ms  356.924583 ms  172.556792 ms  ░░░░░░░▓▓▓▓▓▓▓░░░░░
 denops-massive-plugins-tester-23  187.635666 ms  360.323833 ms  172.688167 ms  ░░░░░░░▓▓▓▓▓▓▓░░░░░
 denops-massive-plugins-tester-24  190.966250 ms  364.060500 ms  173.094250 ms  ░░░░░░░▓▓▓▓▓▓▓░░░░░
 denops-massive-plugins-tester-25  194.580666 ms  367.438458 ms  172.857792 ms  ░░░░░░░▓▓▓▓▓▓▓░░░░░
 denops-massive-plugins-tester-26  197.432708 ms  370.758583 ms  173.325875 ms  ░░░░░░░░▓▓▓▓▓▓▓░░░░
 denops-massive-plugins-tester-27  200.598875 ms  376.026500 ms  175.427625 ms  ░░░░░░░░▓▓▓▓▓▓▓░░░░
 denops-massive-plugins-tester-28  203.669958 ms  378.219625 ms  174.549667 ms  ░░░░░░░░▓▓▓▓▓▓▓░░░░
 denops-massive-plugins-tester-29  207.134583 ms  381.700625 ms  174.566042 ms  ░░░░░░░░▓▓▓▓▓▓▓░░░░
 denops-massive-plugins-tester-78  210.306041 ms  391.451583 ms  181.145542 ms  ░░░░░░░░▓▓▓▓▓▓▓░░░░
 denops-massive-plugins-tester-79  213.512208 ms  392.094708 ms  178.582500 ms  ░░░░░░░░▓▓▓▓▓▓▓░░░░
 denops-massive-plugins-tester-98  216.716833 ms  394.786041 ms  178.069208 ms  ░░░░░░░░▓▓▓▓▓▓▓░░░░
 denops-massive-plugins-tester-50  219.816458 ms  397.509916 ms  177.693458 ms  ░░░░░░░░▓▓▓▓▓▓▓░░░░
 denops-massive-plugins-tester-51  223.263333 ms  405.092000 ms  181.828667 ms  ░░░░░░░░░▓▓▓▓▓▓▓░░░
 denops-massive-plugins-tester-52  226.451166 ms  405.594125 ms  179.142959 ms  ░░░░░░░░░▓▓▓▓▓▓▓░░░
 denops-massive-plugins-tester-53  229.573041 ms  406.925916 ms  177.352875 ms  ░░░░░░░░░▓▓▓▓▓▓▓░░░
 denops-massive-plugins-tester-54  232.987958 ms  410.304833 ms  177.316875 ms  ░░░░░░░░░▓▓▓▓▓▓▓░░░
 denops-massive-plugins-tester-55  235.881291 ms  413.858291 ms  177.977000 ms  ░░░░░░░░░▓▓▓▓▓▓▓░░░
 denops-massive-plugins-tester-56  239.400666 ms  417.448333 ms  178.047667 ms  ░░░░░░░░░▓▓▓▓▓▓▓░░░
 denops-massive-plugins-tester-57  242.316958 ms  420.824833 ms  178.507875 ms  ░░░░░░░░░▓▓▓▓▓▓▓░░░
 denops-massive-plugins-tester-58  245.416250 ms  424.267666 ms  178.851416 ms  ░░░░░░░░░░▓▓▓▓▓▓▓░░
 denops-massive-plugins-tester-59  248.857708 ms  434.126708 ms  185.269000 ms  ░░░░░░░░░░▓▓▓▓▓▓▓░░
 denops-massive-plugins-tester-99  251.971750 ms  434.989625 ms  183.017875 ms  ░░░░░░░░░░▓▓▓▓▓▓▓░░
 denops-massive-plugins-tester-88  255.146125 ms  435.701208 ms  180.555083 ms  ░░░░░░░░░░▓▓▓▓▓▓▓░░
 denops-massive-plugins-tester-77  258.628541 ms  437.329333 ms  178.700792 ms  ░░░░░░░░░░▓▓▓▓▓▓▓░░
 denops-massive-plugins-tester-80  261.792250 ms  441.105958 ms  179.313708 ms  ░░░░░░░░░░▓▓▓▓▓▓▓░░
 denops-massive-plugins-tester-81  264.948666 ms  444.506000 ms  179.557334 ms  ░░░░░░░░░░▓▓▓▓▓▓▓░░
 denops-massive-plugins-tester-82  268.109583 ms  447.634250 ms  179.524667 ms  ░░░░░░░░░░▓▓▓▓▓▓▓░░
 denops-massive-plugins-tester-83  271.291583 ms  451.211875 ms  179.920292 ms  ░░░░░░░░░░░▓▓▓▓▓▓▓░
 denops-massive-plugins-tester-84  274.678416 ms  457.522666 ms  182.844250 ms  ░░░░░░░░░░░▓▓▓▓▓▓▓░
 denops-massive-plugins-tester-85  277.854875 ms  458.029416 ms  180.174541 ms  ░░░░░░░░░░░▓▓▓▓▓▓▓░
 denops-massive-plugins-tester-86  281.085208 ms  458.213500 ms  177.128292 ms  ░░░░░░░░░░░▓▓▓▓▓▓▓░
 denops-massive-plugins-tester-30  284.607125 ms  458.407583 ms  173.800458 ms  ░░░░░░░░░░░▓▓▓▓▓▓▓░
 denops-massive-plugins-tester-31  288.068250 ms  458.587541 ms  170.519291 ms  ░░░░░░░░░░░▓▓▓▓▓▓░░
 denops-massive-plugins-tester-32  291.724250 ms  458.764500 ms  167.040250 ms  ░░░░░░░░░░░▓▓▓▓▓▓░░
 denops-massive-plugins-tester-33  309.781666 ms  458.957083 ms  149.175417 ms  ░░░░░░░░░░░░▓▓▓▓▓▓░
 denops-massive-plugins-tester-34  310.093416 ms  459.133875 ms  149.040459 ms  ░░░░░░░░░░░░▓▓▓▓▓▓░
 denops-massive-plugins-tester-35  310.773958 ms  459.372291 ms  148.598333 ms  ░░░░░░░░░░░░▓▓▓▓▓▓░
 denops-massive-plugins-tester-36  311.215375 ms  459.557625 ms  148.342250 ms  ░░░░░░░░░░░░▓▓▓▓▓▓░
 denops-massive-plugins-tester-37  311.699625 ms  459.661375 ms  147.961750 ms  ░░░░░░░░░░░░▓▓▓▓▓▓░
 denops-massive-plugins-tester-38  312.199000 ms  459.751041 ms  147.552041 ms  ░░░░░░░░░░░░▓▓▓▓▓▓░
 denops-massive-plugins-tester-39  313.664958 ms  459.846250 ms  146.181292 ms  ░░░░░░░░░░░░▓▓▓▓▓░░
 denops-massive-plugins-tester-89  317.001958 ms  459.958208 ms  142.956250 ms  ░░░░░░░░░░░░▓▓▓▓▓░░
 denops-massive-plugins-tester-87  320.254416 ms  460.063583 ms  139.809167 ms  ░░░░░░░░░░░░░▓▓▓▓▓░
  denops-massive-plugins-tester-1  324.308916 ms  460.174291 ms  135.865375 ms  ░░░░░░░░░░░░░▓▓▓▓▓░
  denops-massive-plugins-tester-2  328.218500 ms  460.257875 ms  132.039375 ms  ░░░░░░░░░░░░░▓▓▓▓▓░
  denops-massive-plugins-tester-3  332.034541 ms  460.394666 ms  128.360125 ms  ░░░░░░░░░░░░░▓▓▓▓▓░
  denops-massive-plugins-tester-4  335.738750 ms  460.505416 ms  124.766666 ms  ░░░░░░░░░░░░░▓▓▓▓▓░
  denops-massive-plugins-tester-5  339.303000 ms  460.597291 ms  121.294291 ms  ░░░░░░░░░░░░░▓▓▓▓░░
  denops-massive-plugins-tester-6  342.763791 ms  460.694541 ms  117.930750 ms  ░░░░░░░░░░░░░░▓▓▓▓░
  denops-massive-plugins-tester-7  346.216666 ms  460.780166 ms  114.563500 ms  ░░░░░░░░░░░░░░▓▓▓▓░
  denops-massive-plugins-tester-8  349.488583 ms  460.879291 ms  111.390708 ms  ░░░░░░░░░░░░░░▓▓▓▓░
  denops-massive-plugins-tester-9  353.195333 ms  460.968166 ms  107.772833 ms  ░░░░░░░░░░░░░░▓▓▓▓░
 denops-massive-plugins-tester-60  356.801833 ms  461.070083 ms  104.268250 ms  ░░░░░░░░░░░░░░▓▓▓▓░
 denops-massive-plugins-tester-61  360.214333 ms  461.159875 ms  100.945542 ms  ░░░░░░░░░░░░░░▓▓▓▓░
 denops-massive-plugins-tester-62  363.738416 ms  461.261500 ms   97.523084 ms  ░░░░░░░░░░░░░░▓▓▓░░
 denops-massive-plugins-tester-63  367.180041 ms  461.372291 ms   94.192250 ms  ░░░░░░░░░░░░░░░▓▓▓░
 denops-massive-plugins-tester-64  370.581708 ms  461.465916 ms   90.884208 ms  ░░░░░░░░░░░░░░░▓▓▓░
 denops-massive-plugins-tester-65  375.769625 ms  461.568333 ms   85.798708 ms  ░░░░░░░░░░░░░░░▓▓▓░
 denops-massive-plugins-tester-66  377.885875 ms  461.666958 ms   83.781083 ms  ░░░░░░░░░░░░░░░▓▓▓░
 denops-massive-plugins-tester-10  381.359250 ms  461.791166 ms   80.431916 ms  ░░░░░░░░░░░░░░░▓▓▓░
 denops-massive-plugins-tester-11  384.480583 ms  461.877541 ms   77.396958 ms  ░░░░░░░░░░░░░░░▓▓▓░
 denops-massive-plugins-tester-12  387.891291 ms  461.977708 ms   74.086417 ms  ░░░░░░░░░░░░░░░▓▓▓░
 denops-massive-plugins-tester-13  391.844375 ms  462.085458 ms   70.241083 ms  ░░░░░░░░░░░░░░░░▓▓░
 denops-massive-plugins-tester-14  394.568916 ms  462.175166 ms   67.606250 ms  ░░░░░░░░░░░░░░░░▓▓░
 denops-massive-plugins-tester-15  397.223125 ms  462.266625 ms   65.043500 ms  ░░░░░░░░░░░░░░░░▓▓░
 denops-massive-plugins-tester-16  404.908750 ms  462.356166 ms   57.447416 ms  ░░░░░░░░░░░░░░░░▓▓░
 denops-massive-plugins-tester-17  405.301541 ms  462.507416 ms   57.205875 ms  ░░░░░░░░░░░░░░░░▓▓░
 denops-massive-plugins-tester-18  406.744250 ms  462.604708 ms   55.860458 ms  ░░░░░░░░░░░░░░░░▓▓░
 denops-massive-plugins-tester-19  409.977958 ms  462.701083 ms   52.723125 ms  ░░░░░░░░░░░░░░░░▓▓░
denops-massive-plugins-tester-100  413.595125 ms  462.837208 ms   49.242083 ms  ░░░░░░░░░░░░░░░░▓▓░
 denops-massive-plugins-tester-68  417.253000 ms  462.926791 ms   45.673791 ms  ░░░░░░░░░░░░░░░░░▓░
 denops-massive-plugins-tester-69  420.647833 ms  463.042250 ms   42.394417 ms  ░░░░░░░░░░░░░░░░░▓░
 denops-massive-plugins-tester-67  424.006208 ms  463.134833 ms   39.128625 ms  ░░░░░░░░░░░░░░░░░▓░
 denops-massive-plugins-tester-97  433.645875 ms  463.241416 ms   29.595541 ms  ░░░░░░░░░░░░░░░░░▓░
 denops-massive-plugins-tester-90  434.380666 ms  463.331708 ms   28.951042 ms  ░░░░░░░░░░░░░░░░░▓░
 denops-massive-plugins-tester-91  435.276541 ms  463.421666 ms   28.145125 ms  ░░░░░░░░░░░░░░░░░▓░
 denops-massive-plugins-tester-92  437.199125 ms  463.528208 ms   26.329083 ms  ░░░░░░░░░░░░░░░░░▓░
 denops-massive-plugins-tester-93  440.879958 ms  463.625250 ms   22.745292 ms  ░░░░░░░░░░░░░░░░░░▓
 denops-massive-plugins-tester-94  444.073875 ms  463.731041 ms   19.657166 ms  ░░░░░░░░░░░░░░░░░░▓
 denops-massive-plugins-tester-95  447.366000 ms  463.818333 ms   16.452333 ms  ░░░░░░░░░░░░░░░░░░▓
 denops-massive-plugins-tester-96  450.854833 ms  463.928375 ms   13.073542 ms  ░░░░░░░░░░░░░░░░░░▓
 denops-massive-plugins-tester-40  454.167208 ms  464.012750 ms    9.845542 ms  ░░░░░░░░░░░░░░░░░░▓
 denops-massive-plugins-tester-41  457.851000 ms  464.104000 ms    6.253000 ms  ░░░░░░░░░░░░░░░░░░▓
───────────────────────────────────────────────────────────────────────────────────────────────────
```
