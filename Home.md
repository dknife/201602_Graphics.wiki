<h2><a href="https://github.com/dknife/dknife.github.io/wiki">강영민 홈페이지로 돌아가기</a></h2>

###2016-2학기 동명대학교 게임공학과

### 3D 그래픽스 프로그래밍 (2016학년도 2학기)
--------------------------------

수업의 목표: 게임과 3차원 콘텐츠 제작에 필요한 그래픽스 관련 지식을 이해하고 OpenGL을 이용하여 구현한다.

[[성적확인]]

#### 강의 교재

게임프로그래머를 위한 수학과 OpenGL 프로그래밍 - 강영민 - GS인터비전


#### 과제

과제 1: freeglut가 설치된 환경에서 OpenGL 윈도우를 띄우고 창의 타이틀바에 자신의 이름을 새긴다.

과제 2: 실습 1-2를 참조하여 삼각형이 움직이는 프로그램을 작성하라.

과제 3: 실습 2-1의 내용을 개선하여 타원모양의 뚜껑을 카트 위에 씌워 보라.

과제 4: (드디어 게임이다!) 사각형 좌우 윗면에 부딪히고 돌아다니는 공을 구현하라. 아래쪽 면은 뚫여있으며 키보드로 조작할 수 있는 판으로 떨어지는 것을 막는다.

과제 5: 태양계 구현

과제 6: 구를 2차원에 배열하고 한 축으로 shininess가 변화하도록 한다. 광원은 이 배열 주위를 회전하면서 조명의 변화를 관찰할 수 있다.


과제 7: 실습 8을 개선하여 광원의 특성을 포인트, 스포트라이트, 방향광원으로 바꾸어 볼 수 있도록 하라. (각각의 광원이 어디에서 어디를 비추는지 가시화한다.)

과제 8: 플랫 셰이딩으로 구현된 메시 그리기를 개선하여 정점별 법선 벡터를 계산하고 이를 이용하여 부드러운 셰이딩이 가능하도록 하라.

과제 9: 텍스처 좌표 자동 생성

------------------

#### 기말고사 
[고사 모범 답안 ]
(https://github.com/dknife/201602_Graphics/tree/master/Ex_code/FinalExam/FinalExam)

<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/finalExam.PNG height=150>

#### 실습

[[실습 12 보조 자료 - GLEW 라이브러리]] - 윈도우에서 multitexture 구현시 필요

[실습 12-1- 복수의 텍스처 사용]
(https://github.com/dknife/201602_Graphics/tree/master/Ex_code/Ex12_01_MultipleTextures/Ex12_01_MultipleTextures)

[실습 12-2- multitexture  : Glew 사용]
(https://github.com/dknife/201602_Graphics/tree/master/Ex_code/Ex12_02_multitexture/Ex12_02_multitexture)

<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/multipleTextures.PNG height=150>
<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/multitexture.PNG height=150>


[실습 11 보조 자료 - STBImage library] (https://drive.google.com/file/d/0B96J3vKcFScNS1Q3VTJabk55ZUU/view?usp=sharing)

[실습 11-1- 간단한 텍스처 생성]
(https://github.com/dknife/201602_Graphics/blob/master/Ex_code/Ex11_01_TextureSimple/Ex11_01_TextureSimple/main.cpp)

[실습 11-2- 텍스처 파라미터]
(https://github.com/dknife/201602_Graphics/blob/master/Ex_code/Ex11_2_TextureParameters/Ex11_2_TextureParameters/main.cpp)

[실습 11-3- 텍스처 이미지 로딩]
(https://github.com/dknife/201602_Graphics/tree/master/Ex_code/Ex11_03_imageLoad/Ex11_03_imageLoad)

[실습 11-4- 텍스처 자동 생성]
(https://github.com/dknife/201602_Graphics/tree/master/Ex_code/Ex_11_04_TexGen/Ex_11_04_TexGen)



<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/textureSimple.PNG height=150>
<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/texParameters.PNG height=150>
<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/textureImage.PNG height=150>
<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/spheremap.PNG height=150>

[실습 10-1- 간단한 메시 읽기]
(https://github.com/dknife/201602_Graphics/tree/master/Ex_code/Ex10_MeshSimple/Ex10_MeshSimple)

[실습 10-2- 메시 클래스 구현]
(https://github.com/dknife/201602_Graphics/tree/master/Ex_code/Ex10_02_MeshClass/Ex10_02_MeshClass)

[실습 10-3- 메시 플랫 셰이딩]
(https://github.com/dknife/201602_Graphics/tree/master/Ex_code/Ex10_03_MeshClassUpdate/Ex10_03_MeshClassUpdate)

[실습 10-4- 메시 스무드 셰이딩]
(https://github.com/dknife/201602_Graphics/tree/master/Ex_code/Ex10_5_SmoothMesh/Ex10_5_SmoothMesh)


<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/mesh.PNG height=150>
<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/meshclass.PNG height=150>
<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/meshFlat.PNG height=150>


[실습 9-1- 법선을 이용한 조명 렌더링을 위한 지형 데이터 생성]
(https://github.com/dknife/201602_Graphics/blob/master/Ex_code/Ex09_LightWithMyGeometry/Ex09_LightWithMyGeometry/main.cpp)

[실습 8-1- 조명 실습을 위한 OpenGL 코드]
(https://github.com/dknife/201602_Graphics/tree/master/Ex_code/Ex08_01_Lights/Ex08_01_Lights)

<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/SpotLight.PNG height=150>
<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/PointLight.PNG height=150>


[실습 7-1- 간단한 게임]
(https://github.com/dknife/201602_Graphics/tree/master/Ex_code/SimpleGame/SimpleGame)

[실습 7-2- 간단한 게임 조작기능]
(https://github.com/dknife/201602_Graphics/tree/master/Ex_code/Ex07_SimpleGame/Ex07_SimpleGame)

<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/Ex06Light00.PNG height=150>
<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/Ex06LightEnhanced.PNG height=150>

[실습 6-1- 조명 시작]
(https://github.com/dknife/201602_Graphics/blob/master/Ex_code/Ex06_LightStart/Ex06_LightStart/main.cpp)

[실습 6-2- 조명 개선]
(https://github.com/dknife/201602_Graphics/blob/master/Ex_code/Ex06_02_lightEnhanced/Ex06_02_lightEnhanced/main.cpp)


<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/midTermTank.PNG height=150>

[중간고사 - 탱크]
(https://github.com/dknife/201602_Graphics/blob/master/Ex_code/MidTerm/MidTerm/tank.cpp)

<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/solarSystem1.PNG height=150>
<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/robotArm.PNG height=150>
<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/robotArm2.PNG height=150>

[실습 5-1 - 태양계]
(https://github.com/dknife/201602_Graphics/blob/master/Ex_code/Ex05_01_SoloarSystem/Ex05_01_SoloarSystem/main.cpp)

[실습 5-2 - 로봇 팔]
(https://github.com/dknife/201602_Graphics/blob/master/Ex_code/Ex05_02_RobotArm/Ex05_02_RobotArm/main.cpp)

[실습 5-3 - 로봇 팔 2]
(https://github.com/dknife/201602_Graphics/blob/master/Ex_code/Ex05_03_RobotArmAni/Ex05_03_RobotArmAni/main.cpp)


<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/rotate.PNG height=150>
<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/orbit.PNG height=150>
<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/orbit2.PNG height=150>

[실습 4-1 - 변환 기초 (이동)]
(https://github.com/dknife/201602_Graphics/blob/master/Ex_code/Ex04_01_TransformBasic/Ex04_01_TransformBasic/main.cpp)

[실습 4-2 - 변환 기초 (회전)]
(https://github.com/dknife/201602_Graphics/blob/master/Ex_code/Ex04_02_Rotate/Ex04_02_Rotate/main.cpp)

[실습 4-3 - 변환 기초 (태양, 지구, 달의 궤도)]
(https://github.com/dknife/201602_Graphics/blob/master/Ex_code/Ex04_03_Orbit/Ex04_03_Orbit/main.cpp)

<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/reshape.PNG height=150>
<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/perspective.PNG height=150>

[실습 3-1 - 카메라 설정 기초 (glOrtho)]
(https://github.com/dknife/201602_Graphics/blob/master/Ex_code/Ex03_01_Reshape/Ex03_01_Reshape/main.cpp)


[실습 3-2 - 카메라 설정 기초 (glOrtho + zoom)]
(https://github.com/dknife/201602_Graphics/blob/master/Ex_code/Ex03_02_Zoom/Ex03_02_Zoom/main.cpp)



[실습 3-3 - 카메라 설정 기초 (gluPerspective)]
(https://github.com/dknife/201602_Graphics/blob/master/Ex_code/Ex03_03_Perspective/Ex03_03_Perspective/main.cpp)


<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/Ex02_Cart.PNG height=150>
<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/Ex02_circles.PNG height=150>

[실습 2-2 - 프리미티브 연습 2]
(https://github.com/dknife/201602_Graphics/blob/master/Ex_code/Ex02_02_Circles/Ex02_02_Circles/main.cpp)

[실습 2-1 - 프리미티브 연습]
(https://github.com/dknife/201602_Graphics/blob/master/Ex_code/EX02_Primitives/EX02_Primitives/main.cpp)


<img src=https://github.com/dknife/201602_Graphics/blob/master/Images/FirstGL.PNG height=150>

[실습 1-1 - OpenGL 윈도 생성]
(https://github.com/dknife/201602_Graphics/blob/master/Ex_code/Ex01_FirstOpenGL/Ex01_FirstOpenGL/main.cpp)

[실습 1-2 - 움직이는 점 애니메이션]
(https://github.com/dknife/201602_Graphics/blob/master/Ex_code/Ex01_2_GLAnimation/Ex01_2_GLAnimation/main.cpp)

-----------------------

#### 강의 노트 

[강의 1 - 강의 소개]
(https://github.com/dknife/201602_Graphics/raw/master/LectureNotes/Lec1_Intro.pdf)

[강의 2 - 그래픽스 소개]
(https://github.com/dknife/201602_Graphics/raw/master/LectureNotes/Lec2_GraphicsIntro.pdf)

[강의 3 - OpenGL 실습 시작]
(https://github.com/dknife/201602_Graphics/raw/master/LectureNotes/Lec3_OpenGLIntro.pdf)

[강의 4 - 변환]
(https://github.com/dknife/201602_Graphics/raw/master/LectureNotes/Lec4_OpenGLTransform.pdf)

[강의 5 - 카메라]
(https://github.com/dknife/201602_Graphics/raw/master/LectureNotes/Lec5_OGLCamera.pdf)

[강의 6 - 조명 1]
(https://github.com/dknife/201602_Graphics/raw/master/LectureNotes/Lec6_OGLLightingA.pdf)

[강의 7 - 조명 2]
(https://github.com/dknife/201602_Graphics/raw/master/LectureNotes/Lec7_OGLLightingB.pdf)

[강의 8 - 텍스처]
(https://github.com/dknife/201602_Graphics/raw/master/LectureNotes/Lec8_textureA.pdf)

[강의 9 - 다중 텍스처]
(https://github.com/dknife/201602_Graphics/raw/master/LectureNotes/Lec9_multitexture.pdf)

----------------

[강의 7 보조 자료 메시 데이터]
(https://github.com/dknife/201502_Graphics/tree/master/ExCodes/Data)
[female1.sms](https://github.com/dknife/201502_Graphics/raw/master/ExCodes/Data/female1.sms)

[강의 8 보조 자료 - STB Image Loader]




[[SimpleGame_frame]]

[[2016SmoothMeshTemp]]

[[2016T1_sample]]

[[2016T2_sample]]
- [[2016 STBImage.cpp]]
- [[2016 STBImage.h]]

[[2016T3 sample]]


#### 수시평가




#### 자원

MS Windows용 freeglut 라이브러리: 

[32비트 버전 다운로드](https://github.com/dknife/201502_Graphics/raw/master/Resources/freeglut3.0_32.zip)

[64비트 버전 다운로드](https://github.com/dknife/201502_Graphics/raw/master/Resources/freeglut3.0_64.zip)

http://www.cs.uregina.ca/Links/class-info/315/WWW/Lab1/GLUT/windows.html

