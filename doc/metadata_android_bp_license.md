# METADATA, Android.bp 작성 가이드

패키지 루트에 `METADATA` 파일을 작성한다. 모듈의 `Android.bp`와 같은 경로인 경우가 많다.

## METADATA

```
name: "example"

third_party {
  url {
    type: GIT
    value: "https://sample.fosslight.com/review/platform/vendor/lge/packages/apps/example"
  }
  version: "v1.0"
  license_type: RESTRICTED
}
```

| 필드 | 작성 |
|---|---|
| `name` | 패키지 이름 |
| `third_party.url.type` | 출처는 `ARCHIVE`, `GIT`, `OTHER`. 예시는 `GIT` |
| `third_party.url.value` | `http://`, `https://`, `git://`, `ftp://` URL |
| `third_party.version` | 패키지당 하나. `GIT`이면 태그 또는 커밋 해시 |
| `third_party.license_type` | optional. 자사 모듈은 `RESTRICTED` |

`third_party` 블록은 하나다. 링크가 두 개이면 `url`은 출처 하나이고, `identifier`를 반복한다. 링크별 버전은 그 `identifier.version`에 적는다.

```
name: "example-lib"

third_party {
  url {
    type: GIT
    value: "https://sample.fosslight.com/review/platform/external/example-lib"
  }
  license_type: NOTICE
  identifier {
    type: "Git"
    value: "https://sample.fosslight.com/review/platform/external/example-lib"
    version: "v1.2.0"
  }
  identifier {
    type: "Git"
    value: "https://sample.fosslight.com/review/platform/external/example-lib-mirror"
    version: "v1.1.0"
  }
}
```

## Android.bp

`Android.bp` 상단에 package license를 추가한다.

```
package {
    default_applicable_licenses: ["LGE-Proprietary"],
}
```

자사가 개발한 모듈이 아니면 해당 라이선스를 찾아 작성한다.

```
package {
    default_applicable_licenses: ["Android-Apache-2.0"],
}
```

멀티 라이선스는 배열에 추가한다.

```
package {
    default_applicable_licenses: ["Android-Apache-2.0", "LGE-Proprietary", "MIT"],
}
```
