🎬 K-Movie Box Office Curator (KOBIS API 연동 버전)

이 프로젝트는 Streamlit을 활용하여 한국 영화 데이터를 탐색하는 인터랙티브 웹 애플리케이션입니다.
일반적인 박스오피스 순위(관객 수 내림차순)와 달리, 누적 관객 수 오름차순으로 영화를 정렬하여 독특한 큐레이션 경험을 제공합니다.

🌟 Project Goal (프로젝트 목표)

Unique Curation: KOBIS API를 통해 수집한 국내 영화 데이터를 누적 관객 수 오름차순으로 정렬하여, 평소 발견하기 어려운 영화를 탐색할 수 있도록 합니다.

Simple Search: 사용자에게 부여된 순위 번호(Rank Index)를 입력받아 해당 영화의 상세 정보를 즉시 보여줍니다.

Rich Metadata: 영화 제목, 누적 관객 수, 감독, 장르, 개봉일 등 상세 정보를 함께 제공합니다.

🛠️ How It Works (작동 원리)

앱은 4단계의 구현 흐름을 따릅니다.

Data Acquisition (데이터 수집):

Python requests 라이브러리를 사용하여 KOBIS Open API의 searchMovieList (영화 목록) 및 searchMovieInfo (영화 상세 정보) 엔드포인트를 호출합니다.

Core Logic & Indexing (핵심 로직 및 인덱싱):

API에서 가져온 영화들의 **누적 관객 수(audiCnt)**를 기준으로 오름차순(Ascending) 정렬합니다.

정렬된 리스트에 1부터 N까지의 고유 순위 번호(Rank)를 부여합니다.

User Interface (Streamlit UI):

Streamlit의 st.number_input 컴포넌트를 사용하여 사용자가 원하는 순위 번호를 입력할 수 있는 직관적인 검색창을 제공합니다.

Information Display (정보 표시):

입력된 순위 번호에 해당하는 영화 데이터를 DataFrame에서 찾아, 상세 정보를 사용자 친화적인 레이아웃으로 출력합니다.