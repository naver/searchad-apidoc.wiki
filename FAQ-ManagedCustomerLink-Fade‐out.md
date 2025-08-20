:toc:

---

== FAQ

#### Q. 기존 ManagedCustomerLink API 로 접근가능한 계정목록 (MYCLIENTS) 을 조회하고 있었는데, 신규 API 로는 어떻게 조회 하면 되나요?


1. 자신(사용자)이 구성원으로 포함되어있는 광고계정 목록 조회 API 를 사용하여 광고 계정 목록을 조회 합니다. [/ad-accounts](https://naver.github.io/searchad-apidoc/#/operations/GET/~2Fad-accounts)2. 자신(사용자)이 구성원으로 포함되어있는 관리계정 목록 조회 API 를 사용하여 관리 계정 목록을 조회 합니다. [/manager-accounts](https://naver.github.io/searchad-apidoc/#/operations/GET/~2Fmanager-accounts)
3. 2 에서 조회한 관리 계정 들을 특정 관리 계정의 접근 가능한 광고 계정 목록 조회 API 를 이용하여 접근 가능한 계정목록을 가져옵니다. [/manager-accounts/{managerAccountNo}/child-ad-accounts](https://naver.github.io/searchad-apidoc/#/operations/GET/~2Fmanager-accounts~2F%7BmanagerAccountNo%7D~2Fchild-ad-accounts)
4. 1과 3에서 조회한 광고 계정 목록을 합치면 접근할수 있는 전체 광고 계정 목록이 됩니다.
5. 중복된 권한이 있을경우 더 상위 권한으로 접근할수 있습니다. ( 계정책임자(OWNER) > 운영관리(MASTER) > 운영조회(READ_ONLY) ) 


#### Q. 기존 ManagedCustomerLink API 로 내 계정에 접근가능한 모든 계정(MYMANAGER) 를 조회하고 있었는데, 신규 API 로는 어떻게 조회 하면 되나요? 


1. 광고계정의 구성원 조회 API 를 이용하면 특정 광고계정의 구성원(회원)의 목록을 알수 있습니다. [/ad-accounts/{adAccountNo}/members](https://naver.github.io/searchad-apidoc/#/operations/GET/~2Fad-accounts~2F%7BadAccountNo%7D~2Fmembers)
2. 단 관리계정을 통해서 접근 가능한 회원 목록은 현재 조회가 불가능합니다.