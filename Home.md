# FastAPI 블로그 프로젝트 Wiki

## 📋 목차

1. [프로젝트 개요](#프로젝트-개요)
2. [개발 환경 설정](#개발-환경-설정)
3. [프로젝트 구조](#프로젝트-구조)
4. [API 명세서](#api-명세서)
5. [데이터베이스 스키마](#데이터베이스-스키마)
6. [개발 규칙](#개발-규칙)
7. [Git 브랜치 전략](#git-브랜치-전략)
8. [트러블슈팅](#트러블슈팅)

---

## 프로젝트 개요

### 프로젝트 정보
- **프로젝트명**: FastAPI Blog
- **개발 기간**: 2025.XX.XX - 2025.XX.XX
- **팀원**: 3명
- **기술 스택**:
  - Backend: FastAPI (Python 3.9+)
  - Database: PostgreSQL / SQLite (개발용)
  - ORM: SQLAlchemy
  - Migration: Alembic
  - Authentication: JWT

### 주요 기능
- 사용자 인증 (회원가입/로그인/로그아웃)
- 블로그 포스트 CRUD
- 댓글 시스템
- 카테고리/태그 관리
- 검색 기능
- 페이지네이션

---

## 개발 환경 설정

### 1. 필수 요구사항
```bash
# Python 3.9 이상 필요
python --version

# Git 설치 확인
git --version
```

### 2. 프로젝트 클론 및 가상환경 설정

```bash
# 저장소 클론
git clone https://github.com/[username]/fastapi-blog.git
cd fastapi-blog

# 가상환경 생성
python -m venv venv

# 가상환경 활성화
# Windows
venv\Scripts\activate
# Mac/Linux
source venv/bin/activate

# 의존성 설치
pip install -r requirements.txt
```

### 3. 환경변수 설정

`.env.example` 파일을 복사하여 `.env` 파일 생성

```bash
cp .env.example .env
```

`.env` 파일 내용 수정
```env
# Database
DATABASE_URL=sqlite:///./blog.db
# PostgreSQL 사용시
# DATABASE_URL=postgresql://user:password@localhost/blogdb

# Security
SECRET_KEY=your-secret-key-here
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

# Application
DEBUG=True
HOST=0.0.0.0
PORT=8000
```

### 4. 데이터베이스 초기화

```bash
# 마이그레이션 실행
alembic upgrade head

# 초기 데이터 생성 (선택사항)
python scripts/init_data.py
```

### 5. 개발 서버 실행

```bash
# 개발 서버 실행 (자동 리로드)
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# 또는 스크립트 사용
python run.py
```

서버 실행 후 접속 URL
- API 문서: http://localhost:8000/docs
- 대체 문서: http://localhost:8000/redoc

---

## 프로젝트 구조

```
fastapi-blog/
│
├── app/
│   ├── __init__.py
│   ├── main.py              # FastAPI 앱 진입점
│   ├── config.py             # 설정 관리
│   │
│   ├── api/                  # API 엔드포인트
│   │   ├── __init__.py
│   │   ├── v1/
│   │   │   ├── __init__.py
│   │   │   ├── auth.py       # 인증 관련 엔드포인트
│   │   │   ├── posts.py      # 포스트 관련 엔드포인트
│   │   │   ├── comments.py   # 댓글 관련 엔드포인트
│   │   │   └── users.py      # 사용자 관련 엔드포인트
│   │   └── deps.py           # 의존성 주입
│   │
│   ├── core/                 # 핵심 기능
│   │   ├── __init__.py
│   │   ├── security.py       # 보안, JWT 관련
│   │   └── exceptions.py     # 커스텀 예외
│   │
│   ├── crud/                 # CRUD 작업
│   │   ├── __init__.py
│   │   ├── base.py           # 기본 CRUD 클래스
│   │   ├── crud_post.py
│   │   ├── crud_comment.py
│   │   └── crud_user.py
│   │
│   ├── db/                   # 데이터베이스
│   │   ├── __init__.py
│   │   ├── base.py           # Base 모델
│   │   ├── session.py        # 데이터베이스 세션
│   │   └── init_db.py        # DB 초기화
│   │
│   ├── models/               # SQLAlchemy 모델
│   │   ├── __init__.py
│   │   ├── post.py
│   │   ├── comment.py
│   │   └── user.py
│   │
│   ├── schemas/              # Pydantic 스키마
│   │   ├── __init__.py
│   │   ├── post.py
│   │   ├── comment.py
│   │   └── user.py
│   │
│   └── utils/                # 유틸리티 함수
│       ├── __init__.py
│       └── pagination.py
│
├── alembic/                  # 데이터베이스 마이그레이션
│   ├── versions/
│   └── alembic.ini
│
├── tests/                    # 테스트
│   ├── __init__.py
│   ├── conftest.py
│   ├── test_auth.py
│   └── test_posts.py
│
├── scripts/                  # 유틸리티 스크립트
│   └── init_data.py
│
├── .env.example             # 환경변수 예제
├── .gitignore
├── requirements.txt         # 의존성 목록
├── README.md
└── run.py                   # 서버 실행 스크립트
```

---

## API 명세서

### 인증 (Authentication)

#### POST /api/v1/auth/register
사용자 회원가입

**Request Body:**
```json
{
  "email": "user@example.com",
  "username": "username",
  "password": "password123"
}
```

**Response (201):**
```json
{
  "id": 1,
  "email": "user@example.com",
  "username": "username",
  "created_at": "2025-01-30T12:00:00"
}
```

#### POST /api/v1/auth/login
로그인

**Request Body:**
```json
{
  "username": "username",
  "password": "password123"
}
```

**Response (200):**
```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGc...",
  "token_type": "bearer"
}
```

### 포스트 (Posts)

#### GET /api/v1/posts
포스트 목록 조회

**Query Parameters:**
- `skip`: 건너뛸 개수 (default: 0)
- `limit`: 조회할 개수 (default: 10)
- `category`: 카테고리 필터 (optional)
- `tag`: 태그 필터 (optional)

**Response (200):**
```json
{
  "items": [
    {
      "id": 1,
      "title": "First Post",
      "content": "Content here...",
      "author": "username",
      "created_at": "2025-01-30T12:00:00",
      "updated_at": "2025-01-30T12:00:00",
      "comments_count": 5
    }
  ],
  "total": 100,
  "page": 1,
  "pages": 10
}
```

#### POST /api/v1/posts
포스트 작성 (인증 필요)

**Headers:**
```
Authorization: Bearer {token}
```

**Request Body:**
```json
{
  "title": "New Post",
  "content": "Post content...",
  "category": "Tech",
  "tags": ["python", "fastapi"]
}
```

#### GET /api/v1/posts/{post_id}
특정 포스트 조회

#### PUT /api/v1/posts/{post_id}
포스트 수정 (작성자만 가능)

#### DELETE /api/v1/posts/{post_id}
포스트 삭제 (작성자만 가능)

---

## 데이터베이스 스키마

### Users 테이블
| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|----------|------|
| id | Integer | PK, AUTO_INCREMENT | 사용자 ID |
| email | String(100) | UNIQUE, NOT NULL | 이메일 |
| username | String(50) | UNIQUE, NOT NULL | 사용자명 |
| hashed_password | String | NOT NULL | 해시된 비밀번호 |
| is_active | Boolean | DEFAULT TRUE | 활성화 상태 |
| created_at | DateTime | NOT NULL | 생성일시 |

### Posts 테이블
| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|----------|------|
| id | Integer | PK, AUTO_INCREMENT | 포스트 ID |
| title | String(200) | NOT NULL | 제목 |
| content | Text | NOT NULL | 내용 |
| author_id | Integer | FK(users.id) | 작성자 ID |
| category | String(50) | | 카테고리 |
| created_at | DateTime | NOT NULL | 생성일시 |
| updated_at | DateTime | | 수정일시 |

### Comments 테이블
| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|----------|------|
| id | Integer | PK, AUTO_INCREMENT | 댓글 ID |
| content | Text | NOT NULL | 내용 |
| post_id | Integer | FK(posts.id) | 포스트 ID |
| author_id | Integer | FK(users.id) | 작성자 ID |
| created_at | DateTime | NOT NULL | 생성일시 |

---

## 개발 규칙

### 코드 스타일
- PEP 8 준수
- Black 포매터 사용
- isort로 import 정렬
- pylint/flake8로 코드 검사

```bash
# 코드 포매팅
black app/
isort app/

# 린팅
flake8 app/
pylint app/
```

### 명명 규칙
- **변수/함수**: snake_case 사용 (예: `get_user_by_id`)
- **클래스**: PascalCase 사용 (예: `UserModel`)
- **상수**: UPPER_SNAKE_CASE 사용 (예: `MAX_LIMIT`)
- **파일명**: snake_case 사용 (예: `crud_post.py`)

### API 응답 형식
성공 응답
```json
{
  "status": "success",
  "data": { ... },
  "message": "Successfully retrieved"
}
```

에러 응답
```json
{
  "status": "error",
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [ ... ]
  }
}
```

### 커밋 메시지 컨벤션
```
<type>: <subject>

<body>

<footer>
```

**Type 종류**
- `feat`: 새로운 기능 추가
- `fix`: 버그 수정
- `docs`: 문서 수정
- `style`: 코드 포매팅, 세미콜론 누락 등
- `refactor`: 코드 리팩토링
- `test`: 테스트 추가/수정
- `chore`: 빌드 업무, 패키지 매니저 설정 등

**예시**
```
feat: Add user authentication endpoint

- Implement JWT token generation
- Add login/logout endpoints
- Create user registration logic

Closes #123
```

---

## Git 브랜치 전략

### 브랜치 구조
- `main`: 프로덕션 배포 브랜치
- `develop`: 개발 통합 브랜치
- `feature/*`: 기능 개발 브랜치
- `hotfix/*`: 긴급 버그 수정 브랜치

### 작업 흐름

1. **기능 개발 시작**
```bash
# develop 브랜치에서 시작
git checkout develop
git pull origin develop

# feature 브랜치 생성
git checkout -b feature/post-crud
```

2. **작업 및 커밋**
```bash
git add .
git commit -m "feat: Add post creation API"
```

3. **개발 브랜치와 동기화**
```bash
# develop 최신 변경사항 가져오기
git checkout develop
git pull origin develop

# feature 브랜치로 돌아가서 merge
git checkout feature/post-crud
git merge develop
```

4. **Pull Request 생성**
- GitHub에서 PR 생성
- 코드 리뷰 요청
- 테스트 통과 확인
- develop에 merge

### PR 체크리스트
- [ ] 코드가 정상 동작하는가
- [ ] 테스트를 작성했는가
- [ ] 문서를 업데이트했는가
- [ ] 코드 스타일을 준수했는가
- [ ] PR 설명을 작성했는가

---

## 트러블슈팅

### 자주 발생하는 문제들

#### 1. 데이터베이스 연결 오류
**문제**: "Can't connect to database" 에러 발생

**해결방법**:
```bash
# PostgreSQL 서비스 확인
sudo systemctl status postgresql

# .env 파일의 DATABASE_URL 확인
# 올바른 형식: postgresql://user:password@localhost:5432/dbname
```

#### 2. 마이그레이션 충돌
**문제**: Alembic revision conflict

**해결방법**:
```bash
# 현재 리비전 확인
alembic current

# 헤드 리비전 확인
alembic heads

# 충돌 해결 후 merge
alembic merge -m "merge revisions" rev1 rev2
```

#### 3. JWT 토큰 검증 실패
**문제**: "Could not validate credentials" 에러

**해결방법**:
- SECRET_KEY가 .env에 올바르게 설정되었는지 확인
- 토큰 만료 시간 확인
- Bearer 토큰 형식 확인

#### 4. CORS 에러
**문제**: 프론트엔드에서 API 호출 시 CORS 에러

**해결방법**:
```python
# main.py에 CORS 미들웨어 추가
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

#### 5. Import 에러
**문제**: ModuleNotFoundError 발생

**해결방법**:
```bash
# PYTHONPATH 설정
export PYTHONPATH="${PYTHONPATH}:${PWD}"

# 또는 실행 시 지정
python -m uvicorn app.main:app --reload
```

---

## 추가 리소스

### 유용한 링크
- [FastAPI 공식 문서](https://fastapi.tiangolo.com)
- [SQLAlchemy 문서](https://docs.sqlalchemy.org)
- [Alembic 튜토리얼](https://alembic.sqlalchemy.org/en/latest/tutorial.html)
- [JWT 이해하기](https://jwt.io/introduction)

### 개발 도구
- **API 테스트**: Postman, Insomnia
- **DB 관리**: DBeaver, pgAdmin
- **코드 에디터**: VSCode (추천 익스텐션: Python, Pylance)

### 팀 연락처
- 프로젝트 리더: @username1
- 백엔드 개발: @username2
- 주니어 개발자: @username3

---

## 버전 히스토리

### v1.0.0 (2025-XX-XX)
- 초기 프로젝트 구조 설정
- 사용자 인증 기능 구현
- 포스트 CRUD 구현
- 댓글 시스템 구현

---

*이 문서는 지속적으로 업데이트됩니다. 최종 수정일: 2025-01-30*
