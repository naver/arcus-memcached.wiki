CDC를 위해 [memcached-tag](https://code.google.com/archive/p/memcached-tag/) 를 분석한 결과를 정리합니다.

### tag 기능
- 여러 item을 tag를 사용해 논리적으로 구분하고 특정 tag에 대한 연산을 처리하기 위한 기능  
prefix와 유사하게 생각될 수 있지만, 하나의 item이 여러 tag를 가질 수 있으며,  
prefix는 key의 일부분으로 확인할 수 있지만 tag는 key에 드러나지 않는다는 차이가 있다.

### memcached-tag
- memcached-tag에서는 두 개의 tree를 두어 tag 기능을 구현하고 있습니다.
  + 각 item의 `tags` tree: 해당 item이 어떤 tag들을 가지고 있는지
  + 각 tag의 `keys` tree: 해당 tag에 어떤 item이 속해 있는지

- tag 추가/제거
  + item의 `tags`와 tag의 `keys` 갱신
- item 삭제
  + item의 `tags`를 탐색하며 각 tag의 `keys`에서 key 제거
- tag 단위 명령
  + tag의 `keys` 탐색하며 각 key에 대해 명령 수행

### arcus-memcached에 적용한다면
- collection을 이미 사용하고 있으므로 별도의 tree 구조를 구현할 필요는 없을 것으로 보입니다.
- 현재 Cache 동기화 구현 시 `column 변경 => item update` 형태로 동작하여 key->tag 방향 참조는 사용하지 않으므로  
`arcus:tag-<tagname>`를 key로, 해당 태그에 속한 item의 key들을 value로 갖는 set 또는 list를 두어 사용하면  
tag 기능을 구현할 수 있습니다.