<!-- wiki markdown file-->

Home
===

이 문서는 Assignment2의 파일 비교 프로그램의 함수들의 역할, 파라메터, 반환형 등 특징을 기술하기 위한 문서이다.

상한한 코드는 main.c 파일에서 확인할 수 있다.

## 사용 헤더

<prev><code>
#include <stdio.h>

#include <sys/types.h>  

#include <sys/stat.h>  

#include <unistd.h>  

#include <time.h>  
</code></prev>

## 사용 함수 명

* filestat1  
파일 1의 정보를 가져오는 함수
* filestat2  
파일 1의 정보를 가져오는 함수
* filetime1  
파일 1의 시간 정보를 가져오는 함수
* filetime2  
파일 1의 시간 정보를 가져오는 함수
* sizecmp  
두 개의 파일 크기를 비교하는 함수
* blockcmp  
두 개의 파일 블락 수를 비교하는 함수
* datacmp  
두 개의 파일 수정 날짜를 비교하는 함수
* timecmp  
두개의 파일 수정 시간을 비교하는 함수


# 결과 화면
