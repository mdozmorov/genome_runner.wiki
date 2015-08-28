* http://www.integrativegenomics.org/results_shiny?id=example1 - default single-column data vs. encHistone
* http://www.integrativegenomics.org/result?id=example2 - default multiple data vs. RoadmapHistone
* http://www.integrativegenomics.org/results_shiny?id=y2srxoce5snn91r46ewk93tugjeuhwtf - 39 diseases, encHistone (DEGFS chokes)
* http://www.integrativegenomics.org/result?id=g601ldvc5fixnwq2dmznkdiir9pf26jk - 39 diseases, encDNase
* http://www.integrativegenomics.org/result?id=tmu7k4vampdx4ea3ervd0xst1a8dxgo9 - 39 diseases, roadmapHistone_bPk
* http://www.integrativegenomics.org/result?id=ihigxr7u7gn4u5kvqybeq6ya3oqsqezq - 39 diseases, encBroadHmm (DEGFS chokes)
* http://www.integrativegenomics.org/result?id=1bassv6rj0n1splxfpekovl334rv2fis - 39 diseases, encTFBS_cellspecific (DEGFS chokes)
* http://www.integrativegenomics.org/result?id=vlyxj9y3ryurs98ocn5d5skume6ncz1f - 39 diseases, encTFBS_clustered
* http://www.integrativegenomics.org/result?id=f7esifmp0v7jfn0cvxos9d9tw2cmni0d - 39 diseases, encChromHmm (DEGFS chokes)
* http://www.integrativegenomics.org/result?id=1b1n4akdd0q3ehdsghzbmbb8u4uyic0m - 39 diseases, encChromCombined
* http://www.integrativegenomics.org/result?id=61x06kzctv1jndsz1wka343zoiqfen4p - 39 diseases, encSegway (DEGFS chokes)
* http://www.integrativegenomics.org/result?id=7l68dlxk853e1idc7jstvxb6gnv73ruc - roadmapDNase_bPk
* http://www.integrativegenomics.org/result?id=5n6sjrzlvoigbg1qnxifzk7mp5k96fja - roadmapHistone_gPk-imputed (DEGFS stalls on activated progress bar, then nothing, even download, doesn't work. Or, it chokes as others)
* http://www.integrativegenomics.org/result?id=b42zpgjxnupgl50wvxtzqy06hbnqo9yt - roadmapHistone_gPk-processed (DEGFS chokes)
* http://www.integrativegenomics.org/result?id=tso54mlx292jie1fg1ijoe80f0eovaz6 - roadmapHistone_nPk-imputed (crashed)
* http://www.integrativegenomics.org/result?id=mok7p9fho85cx42vz61tlqwr16a095wz - re-running roadmapHistone_nPk-imputed
* http://www.integrativegenomics.org/result?id=afojl8unnnd3gcythad1ots1dx7bej65 - roadmapHistone_nPk-processed (crashed)
* http://www.integrativegenomics.org/result?id=ci5rblk5sbegb6j7demmsmqdgljd2ac7  re-running roadmapHistone_nPk-processed 
* http://www.integrativegenomics.org/result?id=pw9d9rkucy2i811ju3fblqagnaf9phr9 - roadmapChrom15 (strange results, multiple crashes)
* http://www.integrativegenomics.org/result?id=igibqnyrxv1xuagjcxxs4v75byujplxt - re-running roadmapChrom15
* http://www.integrativegenomics.org/result?id=x4sg6907gnt5okopt06dpo4ovtfkvdbq - roadmapChrom18 (crashed)
* http://www.integrativegenomics.org/result?id=d4f2uecf1toipe3avwza7gwcmtolvav0 - re-running roadmapChrom18
* http://www.integrativegenomics.org/result?id=bihepq3sr9zc606b5p89q27xnkxhgbl1 - roadmapChrom25 (DEGFS stalls on activated progress bar, then nothing, even download, doesn't work. Or, it chokes as others)


_____
### Misc tests
* http://www.integrativegenomics.org/result?id=zjlfhw02z2nb671dec5ymf3xqr0v1ij8 - 4 diseases vs. all Cistrome, snp142Common
* http://www.integrativegenomics.org/result?id=3f3l9gdwahhytk1bhlrdm66q1mve2tkr - 4 diseases vs. all Fantom, snp142Common
_____
### Old, not used
* http://162.216.114.51/results_shiny?id=6laqd7v4kjtje5tx8mne8hnyjm977nqv - small run, annot
* http://162.216.114.51/results_shiny?id=8fv2hytakt4vuwhvk4ftvwoxzorutg73 - one column run
* http://162.216.114.51/results_shiny?id=qnbjjq59qbbbqp04q0hjtk633epme1b7 - Spearman clustering breaks, incurable due to error at as.hclust(dend), line 474, Error: all(vapply(s, is.integer, NA)) is not TRUE

* http://162.216.114.51/results_shiny?id=lhkyaf2ag6zb8eox8mmjkwmilupbjd3x + 30 FOIs ai vs chromHMM, ai bkg
* http://162.216.114.51/results_shiny?id=taw4j8nw6gmvma22o4hgrjpfif4amdmq - DNase run, no cellspecific

* http://162.216.114.51/results_shiny?id=eedsambb7fplmc3ovivmkycfloohh3l5 + big run, grweb_ENCODE (no DEGFS, cell type appears but not refreshes)
* http://162.216.114.51/results_shiny?id=v3pf5xhtgyfr64pegq65ougt04lzux0v + DNase run, no cellspecific grweb_DNAse
* http://162.216.114.51/results_shiny?id=zf8mhjovvpnzjy74eaigc18m8r4zqt98 + big run, grweb_Histone1-2 (no DEGFS)
* http://162.216.114.51/results_shiny?id=go4eyynnhs2scp7g4lyjeujtk57umaty + big run, grweb_Histone5-ChromSt1
* http://162.216.114.51/result?id=8v0uhjp62o1blunrrqs2njpl5fmcag8q - big run, grweb_Histone3 (no DEGFS)
* http://162.216.114.51/result?id=yhigs2hxwg08czh5zxa3ek5r4f7tsa2d - big run, grweb_Histone4 (no DEGFS)
* http://162.216.114.51/result?id=78wlv43pb9v9t45yzq34tosoy20clrio - big run, grweb_Roadmap (no enrichment tables, no DEGFS, no cellspecific)
* http://www.integrativegenomics.org/result?id=ey6zzmizv8wblt0spzf9sfg7gx6sk4z7 - big run, 39 ai vs. chromStates25 + annotation

* http://162.216.114.51/results_shiny?id=a5bsye47utjprys85ar1dp60sf2daph9 - incomplete but working Roadmap Histone 3, 4
* http://162.216.114.51/results_shiny?id=0ilekwg75sncrogjk2a4trlhf42w296m - incomplete and broken Roadmap ChrSt 2,3
* http://162.216.114.51/results_shiny?id=xevr95uzjwyfrov3wzhdwv8ubrnr0ots - Broke Roadmap Histone 3,4
* http://162.216.114.51/results_shiny?id=qhaek64o6u8qz3g517o8yb2xi05t3m92 - broken Very big run

----
# Runs of 39 diseases

* http://162.216.114.51/result?id=2nbcfjbl6i8fr690grhpt4ek5satod93 - encHistone (no DEGFS)
* http://162.216.114.51/result?id=c7kz8zdfk262ymy73jccwabu2hjqd8we - encTFBS_cellspecific (no DEGFS, enrichment tables, cellspecific)
* http://162.216.114.51/result?id=gq4wav6wixsx25vunrhe9wdyvsrg18yt - encBroadHMM (no DEGFS)
* http://162.216.114.51/result?id=hys07x21jflq00xdd1eukdb96myjnukt - encChromhmm
* http://162.216.114.51/result?id=vlx2kuvcdry55e5rm0gm0n3fxu4hixul - encCombined + annot
* http://162.216.114.51/result?id=vlx2kuvcdry55e5rm0gm0n3fxu4hixul - encSegway + annot
* http://162.216.114.51/result?id=xx313fbdu8r85tado3h7lqcyd0hmmaaz - roadmapHistone + annot
* http://162.216.114.51/result?id=qn3ejuejzgw5n3guoery3tjipbndon9g - roadmapChromStates15 + annot
* http://162.216.114.51/result?id=6hs29i9gdmxl1f608hzrye3b8fmfxgez - roadmapChromStates18 + annot
* http://162.216.114.51/result?id=k31giq73ec12na53uitgv40iueokxbl9 - roadmapChromStates25 + annot

## OR corrected

* http://162.216.114.51/result?id=jp2j633uvobkq8tsjp0rg50kp0c9o8m5 - encHistoneTier1 + annot

## Misc tests

* http://162.216.114.51/results_shiny?id=t3oa9iooh0mt2krj1howm5y16is6ui2i - Two FOIs, progress bar never stops on "Regulatory similarity heatmap" (need at least 3 FOIs) and the following tabs
* http://162.216.114.51/results_shiny?id=kezwha40nkz946wb6py7xagqlprsfgfq - Three FOIs, progress bar never stops on "Regulatory similarity heatmap" (need at least 5 GFs) and the following tabs
* http://162.216.114.51/results_shiny?id=py4rdowe2jhj90jd9y1sy4c0gsz7t9bj - Three FOIs, "Regulatory similarity heatmap" shows but progress bar never stops.