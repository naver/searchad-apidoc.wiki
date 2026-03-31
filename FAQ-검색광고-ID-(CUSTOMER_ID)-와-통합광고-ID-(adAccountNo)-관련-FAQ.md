## Q. 통합광고 플랫폼 전환 후에도 검색광고 ID(CUSTOMER_ID)는 계속 사용할 수 있나요?
 
A. 네, 검색광고 ID(CUSTOMER_ID)는 Open API에 한하여 계속 유효합니다.
검색광고 Open API 호출 시에는 반드시 기존 검색광고 ID(CUSTOMER_ID)를 사용해야 하며,
통합광고 ID(adAccountNo)로 호출하면 동작하지 않습니다.
 
---
 
## Q. 검색광고 ID(CUSTOMER_ID)에서 통합광고 ID(adAccountNo)를 직접 확인할 수 있나요?
 
A. 검색광고 ID를 통해 직접적으로 통합광고 ID(adAccountNo)를 확인하는 것은 어렵습니다.
또한 현재 통합 플랫폼 UI 내에서도 검색광고 ID를 확인하는 메뉴는 제공되지 않습니다.
 
대신 아래 API를 활용하면 두 ID의 매핑 관계를 확인할 수 있습니다.
 
---
 
## Q. 검색광고 ID(CUSTOMER_ID)와 통합광고 ID(adAccountNo)의 매핑은 어떻게 확인하나요?
 
A. 아래 링크 참고하셔서 접근 가능한 전체 광고 계정 목록을 조회하고,
각 계정의 통합광고 ID(adAccountNo)와 검색광고 ID(CUSTOMER_ID) 매핑을 확인할 수 있습니다.

 
### 참고 링크
 
- FAQ-ManagedCustomerLink-Fade-out:
  https://github.com/naver/searchad-apidoc/wiki/FAQ-ManagedCustomerLink-Fade%E2%80%90out
 
---
 
## Q. 통합광고 ID(adAccountNo)로 검색광고 Open API를 호출할 수 있나요?
 
A. 아니요. 검색광고 Open API에서는 반드시 검색광고 ID(CUSTOMER_ID)를 사용해야 합니다.
통합광고 ID(adAccountNo)로는 API가 동작하지 않습니다.
 
위 FAQ의 매핑 조회 절차를 통해 검색광고 ID를 확인한 후 사용하시기 바랍니다.