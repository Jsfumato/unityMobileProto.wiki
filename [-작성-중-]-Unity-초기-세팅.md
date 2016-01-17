1. 유니티 버전을 맞출 것
2. meta 포맷을 force text로 설정하는 것. 이렇게 함으로서 prefab이나 scene과 같은 바이너리 포맷 파일을 텍스트로 확인할 수 있다.

force text 설정은 [Menu] ­> [Edit] ­> [Project Settings] ­> [Editor]를 연 다음 [Asset Serialization]를 [Force Text]로 변경

git으로 관리하는 경우에는 다음 항목을 ignore에 추가해야한다. 이 항목은 뭔가 바뀔 때마다
갱신되는 데다가 .meta와 소스 코드만 있다면 문제없이 돌아가는 부분들이다.

# =============== #
# Unity generated #
# =============== #
Temp/
Obj/
UnityGenerated/
Library/
Assets/AssetStoreTools*

# ===================================== #
# Visual Studio / MonoDevelop generated #
# ===================================== #
ExportedObj/
*.svd
*.userprefs
*.csproj
*.pidb
*.suo
*.sln
*.user
*.unityproj
*.booproj

# ============ #
# OS generated #
# ============ #
.DS_Store
.DS_Store?
._*
.Spotlight-V100
.Trashes
Icon?
ehthumbs.db
Thumbs.db

3. push할 때는 꼭 meta 파일을 같이 Push할 것
