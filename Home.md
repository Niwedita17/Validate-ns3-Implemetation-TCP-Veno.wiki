# This is a Wiki for Assignment #14 in CO365
## Weekly Progress
### Week 1 (March 6-12, 2020)
* Consulted the course instructor for induction.
* Read the paper and prepared list of important parameters individually.

### Week 2 (March 12-17, 2020)
* Prepared a list of important parameters individually.
Doc Link: https://docs.google.com/document/d/1xPKHRcRl1l925H0kquc0uz7s3Fuut01iTUPOia4l1VQ/edit?ts=5e6bc93e
* Gone through the ns3 implementation of TCP veno.


### Week 3 (March 20-27, 2020)
* Modified ns-3 examples.
* Checked all the parameters to be tested in the source code.

### Week 4 (March 28- April 3, 2020)
* Installed docker
* Read the docker documentation for basic understanding.
* Pulled the docker container.

### Week 5 (April 6-11, 2020)
* Checked ns3 and dce installed in docker container.
* Ran test cases of ns3.
* Checked the source code of ns3 and dce.

### Week 6 (April 13-18, 2020)
* Checked the cwnd calculation in the source code.
* Checked the method to calculate N (N=Actual*(RTT-BaseRTT)=Diff*BaseRTT) in the source code
* Checked the method to update baseRTT in source code.

### Week 7 (April 20-25, 2020)
* Checked the method to compare N & ß value and update cwnd in source code.
* Checked the method to detect packet loss in tcp-veno implementation in ns3.
* Checked the method to update ssthresh in tcp-veno implementation in ns3.

### Week 8 (April 27-May 2, 2020)
* Created .cc file (container_id:/home/ns3dce/dce-linux-dev/source/ns-3-dce/example) for compare tcp-veno implementation in ns3 and linux.
* Added the code for dumbbell topology.

### Week 9 (May 4-9, 2020)
* Added the linux and ns3 plot-scripts (container_id:/home/ns3dce/dce-linux-dev/source/ns-3-dce)
* Added the parse code to obtain plots for Linux (container_id:/home/ns3dce/dce-linux-dev/source/ns-3-dce/utils)

### Week 10 (May 11-15)
* Compared the plots obtained as a result.

## Summary

### List of files modified:
* wscript (container_id:/home/ns3dce/dce-linux-dev/source/ns-3-dce/wscript)

### List of files added:
* linuxPlotScripts (container_id:/home/ns3dce/dce-linux-dev/source/ns-3-dce)
* ns3PlotScripts (container_id:/home/ns3dce/dce-linux-dev/source/ns-3-dce)
* dce-gfc-dumbbell.cc (container_id:/home/ns3dce/dce-linux-dev/source/ns-3-dce/example)
* parse_cwnd.py (container_id:/home/ns3dce/dce-linux-dev/source/ns-3-dce/utils)
* gtk-config-store.h (container_id:/home/ns3dce/dce-linux-dev/source/ns-3-dce/build/include)