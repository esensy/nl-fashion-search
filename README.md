# data-analysis-capstone-design

<div align="center">
<img src="./.github/images/image.png" height="250"/>
</div>

## 📝 프로젝트 소개
본 프로젝트는 사용자가 자연어를 통해 의류를 검색할 수 있는 검색 시스템을 제공합니다. 기존의 키워드 기반 검색 방식을 넘어서, 멀티모달 모델과 벡터 데이터베이스 기술을 활용하여 보다 직관적이고 효율적인 의류 검색 경험을 제공합니다.

## 🔄 Data Pipeline
<img src="./.github/images/pipeline.png" height="300" width="900"/>

### Pipeline 구성요소
- **데이터 수집**: 무신사에서 의류 이미지 및 메타데이터(카테고리, 브랜드, 가격 등) 크롤링
- **데이터 처리**: Qwen, LLaMA 3.2 멀티모달 모델을 활용한 이미지의 텍스트 설명 생성
- **임베딩 생성**: bge-m3-korean 모델을 통한 텍스트 설명의 벡터화
- **데이터 저장**: Qdrant 벡터 데이터베이스를 활용한 임베딩 벡터 및 메타데이터 관리

## 🔍 Service Workflow
<img src="./.github/images/workflow.png" height="300" width="900"/>

### 작동 방식
1. 사용자가 자연어로 원하는 의류를 설명
2. 입력된 텍스트를 벡터로 변환
3. 벡터 데이터베이스에서 유사도 기반 검색 수행
4. 가장 관련성 높은 의류 상품을 사용자에게 제공

## Members
| 이시온 | 임성은 | 최용빈 |
| :-: | :-: | :-: |
| <img src='https://avatars.githubusercontent.com/u/74344298?v=4' height=130 width=130></img> | <img src='https://avatars.githubusercontent.com/u/54938691?v=4' height=130 width=130></img> | <img src='https://avatars.githubusercontent.com/u/64704608?v=4' height=130 width=130></img>
