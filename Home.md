[TOC]

## 1. 개요

OSS_Assign2는 두 파일의 정보를 읽어서 파일의 크기, 블락 수, 수정 날짜, 수정 시간을 비교하는 프로그램이다.

## 2. 함수

- ### filestat 함수

filestat1, filestat2 함수는 파일의 정보를 읽어오는 함수이다. 파일의 크기와 블락 수를 읽어		오며, 읽어오는 파일의 이름은 text1, text2로 고정한다.

- ### filetime 함수


filetime1, filetime2 함수는 파일의 시간 정보를 읽어오는 함수이다.  파일이 수정된 날짜와 시간을 읽어오며, 읽어오는 파일의 이름은 text1, text2로 고정한다.

- ### sizecmp 함수


sizecmp 함수는 파일의 크기를 비교하는 함수이다. 두 파일의 크기를 비교하여 한 쪽이 더 크면 "OOO is bigger"을 출력하고, 크기가 같으면 "sizes are equal"을 출력한다.

- ### blockcmp 함수


blockcmp 함수는 파일의 블럭 수를 비교하는 함수이다. 두 파일의 블럭 수를 비교하여 한 쪽이 더 크면 "OOO is bigger"을 출력하고, 수가 같으면 

- ### datecmp 함수


datecmp 함수는 파일의 수정 날짜를 비교하는 함수이다. 두 파일의 수정 날짜를 비교하여 한 쪽이 더 빠르면 "OOO is early"를 출력하고, 수정 날짜가 같으면 "same time"을 출력한다.

- ### timecmp 함수


timecmp 함수는 파일의 수정 시간을 비교하는 함수이다. 두 파일의 수정 시간을 비교하여 한 쪽이 더 빠르면 "OOO is early"를 출력하고, 수정 시간이 같으면 "same time0"을 출력한다.