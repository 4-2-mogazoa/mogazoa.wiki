# Commit Convention

- feat - 기능구현 , 컴포넌트개발

```jsx
// 터미널 - vim editor 
feat : 모달 컴포넌트 제작

모달페이지 만들었음
근데 기능추가안됌 
```

- fix - 수정사항 (ex . 에러등)
- chore - 자잘한것 (ex . 스타일변경, 파일이름변경등)

```jsx
// 터미널 - vim editor 
chore : 어떤폴더 삭제 
```


- build - package.json 수정시 (ex. 라이브러리 수정시)
- refactor - 마지막 혹은 개인코드 리펙토링할시

# Code Convention
- **Variable** :
    - 최대한 축약없이 정확하게 사용하기
    - Boolean : `is~~`
    - Event Handler : `handle~~`
- **function** :

```
function foo () {
  const abc = () => {}
}

function bar () {
  const abc = () => {}
}

function test () {
  const abc = () => {}
}
```

- **folder :** 폴더명(소문자) , 컴포넌트(파스칼케이스)
- **export** :
    - 컴포넌트라면 export default
    - 이외는 export
    - 여러개 export시 파일이름앞에

```jsx
ex ) 
export default function foo () {}

export default function bar () {}

export default function abc () {}
```

- hook: `use~~`
- data fetching 함수 RESTful 메소드일 때: `get~~` , `post~~` …
- 상수는 모두 대문자 & _로 연결 → const `MAX_HEIGHT` = { };
- 변수 할당의 경우 웬만하면 **`const`** 사용
    - 꼭 불가피하게 원시 데이터 할당 후 변경해야 하는 경우에만 let 사용
- 조건문(if) **early return** 하기! (불가피한 경우 depth는 2까지만!)

- **하위폴더**
    - 상수는 폴더밑에 바로 작성
        
        ```jsx
        constants
        	- a.ts
        	- b.ts
        ```
        
    - apis는 페이지별로 나누기
        
        ```jsx
        apis
        	- landing
        		- getUser.ts
        	- login
        		- postLogin.ts 
        ```
- **폴더 구조**
```
|public
	|-images
	|-icons

|src    
	|-pages [basic]
	|-stories [basic]
	|-styles [basic]
	|-components
                        |-common
                                    |-ex (한 개의 파일이어도 폴더 생성)
                                                      |-Ex.tsx
	|-types
	|-utils
                   |-dateSort.ts
                   |-dateSearch.ts (카테고리 별로 구분, 만약 한 개의 카테고리에 중복되는 함수를 작성한다면 다중 export)
	|-apis
	|-constants
```
- **StoryBook Stoy 경로**
    - Components/Common/파일 이름~
- **반응형 CSS 사이즈 기준**
    - 모바일: 기본
    - 태블릿: md
    - 데스크탑: lg
- **Props Type**
    - type
- **Image**
    - Image태그 사용
    - import 문으로는 상대 경로로만 접근이 가능하여 `const logoIconSrc = '/img/logo.svg'` 이렇게 사용하기로 함