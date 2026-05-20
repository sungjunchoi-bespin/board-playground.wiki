# 🔬 frontend/src/api/profiles.ts

## 🔬 frontend/src/api/profiles.ts

> Section: RealWorld Conduit 클론 · Level: L3 · Code
> 📂 경로: `frontend/src/api/profiles.ts`
> 리뷰 기준: #6 설계, #9 네이밍
> 📌 v1 · 2026-05-20

**📋 한 줄 요약**: 사용자 공개 프로필 조회 + 팔로우/언팔로우 3개 endpoint.

---

### 📍 이 코드의 위치

**L1 아키텍처에서**: 사용자 공개 정보 (auth.ts의 User와 다름 — 본인 정보가 아닌 다른 사람 정보).
**L2 패키지에서**: `api/` 의 Profile 도메인.

---

### 🔗 연관 파일 (See Also)

| 파일 | 관계 | 설명 |
|------|------|------|
| `pages/profile-page.tsx` | 호출 | 3 함수 모두 사용 |

---

### 0. import + 타입

```typescript
import apiClient from "./client";

export interface Profile {
  username: string;
  bio: string | null;
  image: string | null;
  following: boolean;
}

interface ProfileResponse { profile: Profile; }
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 3~8 | `Profile` export | `following`은 "내가 이 사람을 팔로우 중인가" — 백엔드가 호출자 토큰 기준으로 계산 |
| 10 | wrapper interface (export X) | 내부 unwrap용 |

---

### 1. `getProfileApi(username): Promise<Profile>`

```typescript
export async function getProfileApi(username: string): Promise<Profile> {
  const { data } = await apiClient.get<ProfileResponse>(`/profiles/${username}`);
  return data.profile;
}
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 2 | username을 path param으로 사용 | username은 RealWorld에서 유일 식별자 (slug 역할) |

---

### 2. `followUserApi(username): Promise<Profile>`

```typescript
export async function followUserApi(username: string): Promise<Profile> {
  const { data } = await apiClient.post<ProfileResponse>(`/profiles/${username}/follow`);
  return data.profile;
}
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 2 | `POST .../follow` — body 없음 | 액션 자체가 정보. Toggle은 별도 endpoint(아래 unfollow). |
| 3 | 응답으로 `following: true`로 갱신된 Profile 반환 | 호출자가 state를 setProfile(updated)로 갱신 |

---

### 3. `unfollowUserApi(username): Promise<Profile>`

```typescript
export async function unfollowUserApi(username: string): Promise<Profile> {
  const { data } = await apiClient.delete<ProfileResponse>(`/profiles/${username}/follow`);
  return data.profile;
}
```

| 줄 | 의도 | 설명 |
|----|------|------|
| 2 | `DELETE` 메서드 — REST 컨벤션 | "follow 관계를 제거" 의미 |
| — | follow/unfollow가 idempotent | 중복 호출해도 안전 (이미 안 팔로우 중인데 unfollow → 그대로 false) |

---

### 💡 주니어 팁

- **follow/unfollow가 별도 endpoint**: toggle endpoint 하나로 만들 수도 있지만, REST 의미를 명확히 — POST=생성, DELETE=제거. 호출자가 현재 상태를 알고 호출.
- **응답으로 Profile 전체를 받음**: `{success: true}` 같은 단순 응답이 아니라 갱신된 객체를 받음. 호출자가 별도 GET을 안 해도 됨.
