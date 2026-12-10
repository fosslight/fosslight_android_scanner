# METADATA, Android.bp 작성 가이드

`Android.bp`가 있는 동일한 경로에 `METADATA` 파일을 작성한다.

## METADATA

```
third_party {
  url {
    type: GIT
    value: "ssh://sample.fosslight.com/review/platform/vendor/lge/packages/apps/example"
  }
  version: "1.0"
  license_type: RESTRICTED
}
sbom_custom {
  supplier: "Organization: Some Company (OPTIONAL EMAIL)"
  author: "Person: Your Name (your.name@sample.fosslight.com)"
  prohibit_icts: "Yes"
}
```

| 필드 | 작성 |
|---|---|
| `third_party.url.type` | `GIT`만 허용 |
| `third_party.url.value` | remote git URL |
| `third_party.version` | 각 모듈이 정의하는 버전 |
| `third_party.license_type` | 자사 모듈은 `RESTRICTED` (optional) |
| `sbom_custom.supplier` | SBOM Required Field 참조 |
| `sbom_custom.author` | SBOM Required Field 참조 |
| `sbom_custom.prohibit_icts` | SBOM Required Field 참조 |

`third_party` 블록은 하나다. 링크가 두 개이면 `identifier`를 반복하고, 각 링크의 버전은 그 `identifier.version`에 적는다. `primary_source`는 하나만 `true`로 둔다.

```
third_party {
  identifier {
    type: "Git"
    value: "ssh://sample.fosslight.com/review/platform/external/example-lib"
    version: "1.2.0"
    primary_source: true
  }
  identifier {
    type: "Git"
    value: "ssh://sample.fosslight.com/review/platform/external/example-lib-mirror"
    version: "1.1.0"
  }
  license_type: NOTICE
}
sbom_custom {
  supplier: "Organization: Some Company (OPTIONAL EMAIL)"
  author: "Person: Your Name (your.name@sample.fosslight.com)"
  prohibit_icts: "Yes"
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
