```
windows에서 구현할 경우 필요한 선행 작업 (Glew library 설치)
라이브러리 다운로드: http://sourceforge.net/projects/glew/
Zip 파일내의 include/GL에 있는 헤더파일들을 적절한 곳으로 이동 (예: C:\Program Files (x86)\Windows Kits\8.1\Include\um\gl)
Zip 파일내의 library에 있는 glew32.lib 등을 적절한 곳으로 이동 (예: C:\Program Files (x86)\Windows Kits\8.1\Lib\winv6.3\um\x86)
Zip 파일내의 bin에 있는 glew32.dll을 C:\Windows\SysWOW64로 이동
프로젝트의 속성에서 링커->입력->추가종속성: glew32.lib 추가
gl.h 포함하기 전에 glew.h 포함
모든 gl 코드를 사용하기 전에 glewInit(); 호출
```