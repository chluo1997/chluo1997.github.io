---
# Leave the homepage title empty to use the site title
title: ''
date: 2022-10-24
type: landing

sections:
  - block: about.biography
    id: about
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
  - block: collection
    id: News
    content:
      title: News
      text: |-
        - <2026-12> Three papers accepted to USENIX Security.
        - <2026-09> One paper accepted to NDSS.
        - <2026-08> One paper accepted to CCS.
        - <2025-12> Promoted to tenure-track associate professor in the IMAI. 
        - <2025-11> Selected for the Overseas Young Talents Program (海外优青).
        - <2025-08> Received a Young Scientists Fund (Category C) (青年基金C类) grant.
        - <2025-06> One paper accepted to ICSE.
        - <2025-06> One paper accepted to USENIX Security.
        - <2025-02> Joined WHU as a tenure-track assistant professor.
        - <2024-11> One paper accepted to [NDSS 25](https://www.ndss-symposium.org/ndss2025/).
        - <2024-09> One paper accepted to [Oakland 2025](https://sp2025.ieee-security.org/cfpapers.html).
        - <2024-08> One paper accepted to [CCS 2024](https://www.sigsac.org/ccs/CCS2024/).
        - <2024-07-16 Tue> Joined HKU as a postdoctoral researcher.
        - <2024-05-14 Tue> Successfully defended my Ph.D. thesis at CUHK.
      filters:
        folders:
          - newss
    design:
      columns: '2'
      view: compact
  - block: collection
    id: Publications
    content:
      title: Publications
      text: |-
    
        Author with "_" is the student/scholar in my lab; \* indicates the corresponding author.
        
        - **KubeOmni: Detecting and Exploiting Operator-Mediated Privilege Escalation in Kubernetes**

          Zeyang Zhuang, <span style="color: #A00000;">Changhua Luo*</span>.

          In Proceedings of The 36th USENIX Security Symposium, August 2027.

        - **Mise en Place: Environment-Aware Hybrid Fuzzing for PHP Web Applications**

          <u>Jiaming Liang</u>, <span style="color: #A00000;">Changhua Luo*</span>, Qian Wang.

          In Proceedings of The 36th USENIX Security Symposium, August 2027.

        - **Understanding and Detecting Cross–Language Lifetime Bugs in Chromium–OS Integration Layer**

          <span style="color: #A00000;">Changhua Luo</span>, Qian Wang*.

          In Proceedings of The 36th USENIX Security Symposium, August 2027.

        - **Chasing Cookies to the Source: In-browser Data Flow Backtracking for Cookie Compliance Triage**

          Yi Yang, Mingxue Zhang*, Yuxiang Ma, Cong Zhang, Penghui Li, <span style="color: #A00000;">Changhua Luo</span>, Weina Niu, Kui Ren.

          In Proceedings of the 2027 Network and Distributed System Security Symposium (NDSS), March 2027.

        - **Automatically Learning Vulnerability Patterns for Scalable Static Analysis of Web Applications**.

          Penghui Li, Josef Sarfati Korich, Songchen Yao, <span style="color: #A00000;">Changhua Luo</span>, Jianjia Yu, Yinzhi Cao, Junfeng Yang.

          In Proceedings of The 33rd ACM Conference on Computer and Communications Security (CCS), Oct 2026.

        - **Fuzzing JavaScript Engines by Fusing JavaScript and WebAssembly**.

          Jiayi Lin, <span style="color: #A00000;">Changhua Luo*</span>, Mingxue Zhang, Lanteng Lin, Penghui Li, Chenxiong Qian.

          In Proceedings of 48th International Conference on Software Engineering (ICSE), research track, April 2026.

        - **IDFuzz: Intelligent Directed Grey-box Fuzzing**.

          Yiyang Chen, Chao Zhang*, Long Wang*, Wenyu Zhu, <span style="color: #A00000;">Changhua Luo</span>, Nuoqi Gui, Zheyu Ma, Xingjian Zhang, and Bingkai Su.

          In Proceedings of The 34th USENIX Security Symposium, August 2025.

        - **Predator: Directed Web Application Fuzzing for Efficient Vulnerability Validation**. [[PDF]](papers/sp25_predator.pdf)[[code]](https://github.com/cuhk-seclab/Predator)

          Chenlin Wang, Wei Meng, <span style="color: #A00000;">Changhua Luo</span>, and Penghui Li.

          In Proceedings of The 46th IEEE Symposium on Security and Privacy (Oakland), May 2025.

        - **Automatic Library Fuzzing through API Relation Evolvement**. [[PDF]](papers/ndss25_nexzzer.pdf)[[code]](https://figshare.com/s/9539927ac84ee6a7ac14)

          Jiayi Lin, Qingyu Zhang, Junzhe Li, Chenxin Sun, Hao Zhou, <span style="color: #A00000;">Changhua Luo*</span>, and Chenxiong Qian*.

          In Proceedings of The 32nd Annual Network and Distributed System Security Symposium (NDSS), Feb 2025.

        - **Test Suites Guided Vulnerability Validation for Node.js Applications**. [[PDF]](papers/ccs24_jsgo.pdf)[[code]](https://github.com/WHU-seclab/JSGo)

          <span style="color: #A00000;">Changhua Luo</span>, Penghui Li, Wei Meng, Chao Zhang.

          In Proceedings of The 31st ACM Conference on Computer and Communications Security (CCS), Oct 2024.

        - **Holistic Concolic Execution for Dynamic Web Applications via Symbolic Interpreter Analysis**. [[PDF]](papers/sp24_sia.pdf)[[code]](https://github.com/secureweb/symphp)

          Penghui Li, Wei Meng, Mingxue Zhang, Chenlin Wang, <span style="color: #A00000;">Changhua Luo</span>.

          In Proceedings of The 45th IEEE Symposium on Security and Privacy (Oakland), May 2024.

        - **Strengthening Supply Chain Security with Fine-grained Safe Patch Identification**. [[PDF]](papers/icse24_spatch.pdf)[[code]](https://github.com/cuhk-seclab/SPatch)

          <span style="color: #A00000;">Changhua Luo</span>, Wei Meng, Shuai Wang.

          In Proceedings of 46th International Conference on Software Engineering (ICSE), research track, April 2024.

        - **SelectFuzz: Efficient Directed Fuzzing with Selective Path Exploration**. [[PDF]](papers/sp23_selectfuzz.pdf)[[code]](https://github.com/cuhk-seclab/SelectFuzz)

          <span style="color: #A00000;">Changhua Luo</span>, Wei Meng, Penghui Li.

          In Proceedings of The 44th IEEE Symposium on Security and Privacy (Oakland), May 2023.

        - **TChecker: Precise Static Inter-Procedural Analysis for Detecting Taint-Style Vulnerabilities in PHP Applications**. [[PDF]](papers/ccs22_tchecker.pdf)[[code]](https://github.com/cuhk-seclab/TChecker)

          <span style="color: #A00000;">Changhua Luo</span>, Penghui Li, Wei Meng.

          In Proceedings of The 29th ACM Conference on Computer and Communications Security (CCS), Nov 2022.

          <span style="color: red;">&#9733; ACM CCS 2022 Best Paper Honorable Mention, 20/971=2.06%.</span>

        - **On the Feasibility of Automated Built-in Function Modeling for PHP Symbolic Execution**. [[PDF]](papers/www21_xsym.pdf)[[code]](https://github.com/cuhk-seclab/xsym)

          Penghui Li, Wei Meng, Kangjie Lu, <span style="color: #A00000;">Changhua Luo</span>.

          In Proceedings of the 30th Web Conference (WWW), security track, Feb 2021.

  
      filters:
        folders:
          - publications
    design:
      columns: '2'
  - block: collection
    id: Services
    content:
      title: Services
      text: |-
        **Teaching**
        - Software security (2025 Fall, 2026 Fall)
        - Software security experiment (2025 Fall, 2026 Fall)

        **Technical Program Committee**
        - **2027:** USENIX Security, ACM CCS
        - **2026:** The Web Conference (WWW)
        - **2025:** ACM International Workshop on Fuzzing (FUZZING), IEEE Transactions on Software Engineering (TSE)
        - **2024:** IEEE International Conference on Parallel and Distributed Systems (ICPADS)

      filters:
        folders:
          - services1
    design:
      columns: '2'
---
