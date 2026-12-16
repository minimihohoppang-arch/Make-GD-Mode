# Geode Builder 1.0.0
안드로이드용 오프라인 Geode 패키징 도구의 소스 프로젝트입니다. Android 8.0(API 26) 이상을 대상으로 합니다.

## GitHub Actions에서 APK 만들기
1. GitHub에서 새 저장소를 만듭니다.
2. ZIP을 푼 다음 이 프로젝트 폴더 안의 파일과 폴더를 저장소 루트에 올립니다. 숨김 폴더 `.github`도 반드시 포함하세요. 모바일 웹 업로드로 폴더 구조를 유지할 수 없다면 Git 클라이언트나 PC를 사용하세요.
3. Actions 탭에서 `Build Android APK`를 실행하거나 main/master 브랜치에 push합니다.
4. 성공하면 Artifacts의 `Geode-Builder-APK`를 다운로드하고 압축을 풀어 `app-debug.apk`를 확인합니다.
5. 본인이 빌드한 APK인지 확인하고 Android에서 설치합니다. 디버그 APK는 테스트용입니다.

로컬 Android SDK 35 및 Gradle 8.10.2, JDK 17 환경에서도 `gradle :app:assembleDebug`로 빌드할 수 있습니다.

## 사용법
- ZIP 또는 .geode 파일 선택: GitHub Actions ZIP에서 완성된 .geode가 하나 발견되면 변경 없이 추출합니다. PDB는 제외됩니다. 기존 .geode는 ZIP 시그니처만 확인하고 그대로 복사합니다.
- 압축 해제된 폴더 선택: 모드 루트의 mod.json, ID에 맞는 컴파일 바이너리를 확인하고 내부 상대 경로를 유지해 표준 DEFLATE ZIP 기반 .geode를 생성합니다. 이미 패키징할 준비가 된 폴더만 지원하며, 소스 리소스를 Geode CLI처럼 변환하거나 C++를 컴파일하지 않습니다.
- 저장 버튼으로 파일을 원하는 폴더에 저장합니다. Android 시스템 파일 선택기를 사용합니다. 폴더 선택은 시스템에 따라 다운로드 루트가 제한될 수 있으므로 하위 폴더를 선택하세요.
- 입력 당 2GB 및 30,000개 항목 제한. 여러 완성 모드 자동 병합은 지원하지 않습니다. 앱은 인터넷 권한을 요청하지 않습니다.
- ZIP 내부 .geode의 Zstandard 압축을 풀지 않고 원본 바이트를 보존합니다. 압축 해제된 폴더를 재패키징하는 경우 DEFLATE를 사용합니다. 이미 완성된 .geode 내부의 무결성 및 게임 호환성 검사는 수행하지 않습니다.

## 확인 범위
제공된 Globed 2 빌드 ZIP에서 원본과 동일한 .geode를 추출하는 JVM 테스트, 예제 폴더의 경로 보존/디버그 심볼 제외, ZIP 경로 탈출 차단 테스트 통과. 실제 Android APK 빌드 및 기기 설치/실행은 아직 검증하지 않았습니다.
