※ `/regioninfo`의 단축 명령어는 `/rginfo`, `/rgi`입니다.



### 영역 정보창 (HUD)

* `/rghud`

  > 영역 정보창 (HUD) 토글 (자신것만)



### 영역 타이틀 지정

* `/rginfo enter-title <영역 ID> [내용]`

  > 영역 진입시 표시될 타이틀을 지정합니다.

* `/rginfo enter-subtitle <영역 ID> [내용]`

  > 영역 진입시 표시될 서브타이틀을 지정합니다.

* `/rginfo leave-title <영역 ID> [내용]`

  > 영역에서 나갈 때 표시될 타이틀을 지정합니다.

* `/rginfo leave-subtitle <영역 ID> [내용]`

  > 영역에서 나갈 때 표시될 서브타이틀을 지정합니다.

`<영역 ID>`는 WorldGuard의 `/region` 명령어로 생성된 영역의 이름을 의미합니다.  
이미 지정된 타이틀을 삭제하길 원한다면 내용을 비워두면 됩니다.



### 그룹 설정
그룹을 이용하면 동시에 여러 영역에 타이틀을 지정할 수 있습니다.

* `/rginfo newgroup <그룹명>`

  > 새로운 그룹을 생성합니다.

* `/rginfo addregion <그룹명> <영역 ID> ...`

  > 그룹에 영역을 추가합니다.  
    여러개의 영역을 입력해 동시에 추가할 수 있습니다. (띄어쓰기로 구분)

* `/rginfo delregion <그룹명> <영역 ID> ...`

  > 그룹에서 영역을 삭제합니다.  
    여러개의 영역을 입력해 동시에 삭제할 수 있습니다. (띄어쓰기로 구분)

* `/rginfo delgroup <그룹명>`

  > 그룹을 삭제합니다.

**영역 타이틀 지정** 명령어에서, `g:<그룹명>`으로 사용할 수 있습니다.  
예: `/rginfo enter-title g:example [내용]`



### 기타

* `/rginfo reload`

  > 모든 설정 리로드