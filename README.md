# Cache Coherence Traffic Analysis (CCTA)

A gem5-based platform that captures, analyzes, and exports realistic cache-coherence traffic generated during full-system application execution. CCTA supports diverse cache coherence protocols, including MESI and MOESI, enabling researchers to investigate coherence communication across different workloads, cache hierarchies, and protocol configurations. It provides reusable traffic traces and statistical analyses for downstream NoC and computer architecture studies.

#How to use it
-------------------------------------------------------------------------------------------------------------

The directory structure follows the original gem5 organization to facilitate code navigation and customization. To use CCTA, users need to modify the relevant source files under the `gem5/src` directory to integrate CCTA functionalities for capturing and collecting cache-coherence traffic metrics. The required modifications may vary depending on the target cache coherence protocol and system configuration. All collected metrics are directly recorded in gem5's default output files. We also provide a reference script (extract_coherence_stats.py) to extract, consolidate, and analyze the coherence-related metrics from these output files.


#Results
-------------------------------------------------------------------------------------------------------------

Please refer to the paper.



#Project Information
-------------------------------------------------------------------------------------------------------------


Copyright (c) HP-NTU Digital Manufacturing Corporate Lab, Nanyang Technological University, Singapore.

If you find our tool useful in your research, please consider citing:

Guochu Xiong, Xiangzhong Luo, and Weichen Liu. 2025. Learning Cache Coherence Traffic for NoC Routing Design. In Great Lakes Symposium on VLSI 2025 (GLSVLSI '25), June 30--July 2, 2025, New Orleans, LA, USA. ACM, New York, NY, USA, 7 pages. https://doi.org/10.1145/3716368.3735166

Contributors: Guochu Xiong, Xiangzhong Luo, and Weichen Liu.

For comments, questions, or suggestions, please create a GitHub issue or contact us via email.

Guochu Xiong  
guochu001 [AT] e [DOT] ntu [DOT] edu [DOT] sg
