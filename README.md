# Programming 소스 코드 🥱
## 02_counter
vanilla HTML, JavaScript
## React 시작 🦥
```shell
npm create vite@latest .
```
### CounterApp 😴
- `useState(초기값)`
- `onClick={() => set함수(바꿀값)}`
- `onClick={() => set함수((이전state) => 이전state + 1)}`
- `onClick={함수이름}`
### TodoListApp 🧂
- React Component 분리
- for -> htmlFor, class -> className
- props
- `<input id={id} value={} />`, `<label htmlFor={id} />`
- onChange
- 구조 분해 할당
- `...스프레드연산자`
- `<form onSubmit={} />`
- `map()`
- `<TodoItem key={} />`
- `const handleEvent = (event) => {}`
- `{조건식 ? 참 : 거짓}`
- `{조건식 && 참}`, `{!조건식 && 거짓}`
- onKeyDown
- LocalStorage, `useEffect(명령어, [변할값])`
- `style={{}}`
- HomeApp: state를 이용해서 다른 컴포넌트 표시하자
- `npm install react-router-dom`
- ```javascript
    <BrowserRouter>
        <Routes>
            <Route path="/" element={} />
        </Routes>
    </BrowserRouter>
    ```
- ```javascript
    <Link to="/"></Link>
    ```
- `useNavigate()`
- 3416 최주희 1-1	날짜 표시?	★	Date, 컴포넌트 렌더링
- 3416 최주희 1-2	배경색	★	useState, CSS class/style 변경
- 3416 최주희 2-6	마감일 지정	★★	<input type="date">, todo 수정
- 3416 최주희 3-1	추가할 때 맨 위에 표시 하자	★	addTodo() 수정