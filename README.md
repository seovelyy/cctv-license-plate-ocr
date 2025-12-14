# CCTV License Plate Recognition System

YOLO 기반 객체 검출과 OCR을 결합하여 CCTV 영상에서 차량 번호판을 인식하는 딥러닝 기반 시스템입니다.
실제 서비스 환경을 고려해 실시간 영상 처리 및 인식 파이프라인을 구현했습니다.

## Overview
본 프로젝트는 CCTV 영상에서 차량 번호판 영역을 검출하고, 
검출된 영역에 대해 OCR을 적용하여 번호판 문자를 인식하는 시스템입니다.

번호판 영역 검출에는 YOLO 모델을 사용하였으며,
번호판 내부 문자 인식 성능 개선을 위해 OCR 파이프라인을 분리하여 적용했습니다.

## Features
- YOLO 기반 차량 번호판 영역 검출
- OCR을 활용한 번호판 문자 인식
- 실시간 CCTV 영상 스트리밍 처리
- 인식 결과 시각화 (Bounding Box 및 텍스트 Overlay)
- 인식 로그 출력

## Pipeline
1. CCTV 영상 입력
2. YOLO 모델을 통한 번호판 영역 검출
3. 검출된 번호판 이미지 전처리
4. OCR을 통한 문자 인식
5. 인식 결과 후처리 및 시각화

## Demo
📹 Demo Video: results/ 폴더 안에 들어 있음
