### jupyter notebook font

jupyter notebook 
그 밑에 custom이라는 경로를 만드시구요~

C:\home\pd255922\.jupyter\custom\custom.css

일단 Windows 환경이라면 C:\Users\<사용자ID>\.jupyter 폴더에 쥬피터 노트북 설정이 있는데요, 
그 아래에 custom 이라는 이름의 폴더를 만들고, 
그 아래에 custom.css 라는 텍스트 파일을 만든다니다. 

.CodeMirror pre {font-family: Arial; font-size: 14pt; line-height: 140%;}  
.CodeMirror pre {font-family: D2Coding; font-size: 13pt; line-height: 140%;}


---------------
C:\ProgramData\Anaconda3
C:\ProgramData\Anaconda3\envs\TF_CPU

ipython home jupyter notebook

vim home

cd C:\ProgramData\Anaconda3\envs\TF_CPU


conda install -c conda-forge ipython


C:\ProgramData\Anaconda3\envs\TF_CPU\Scripts
jupyter notebook 


1. Command 실행 
2. jupyter notebook --generate-config 입력
3. 사용자 폴더에 .jupyter 폴더 진입

4. jupyter_notebook_config.py 열기

5. #c.NotebookApp.notebook_dir = '' 열찾기 (179 번째 line 정도)

6. 주석제거

7. '' 란 안에 원하는 폴더의 절대 경로 삽입. 단 \ --> / 로 변경 (c:\temp --> c:/temp)

8. 저장 후 jupyter notebook 재실행

  


C:\Users\kusun\.jupyter\jupyter_notebook_config.py
jupyter notebook

(TF_CPU) C:\Windows\system32>conda install -c conda-forge jupyter

