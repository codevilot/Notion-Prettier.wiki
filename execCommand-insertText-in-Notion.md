# 계획 수정
노션의 코드에 프리티어를 적용할 때, 처음에는 클립보드에 값을 저장하고 프리티어에 그 값을 적용하고 붙여넣으려고 시도를 했었다만, 클립보드가 아닌 다른 방식을 이용하기로 하였다. 그래서 다른 방법에 대해 고민하다가 insertText를 이용하기로 결심하였다.
```
document.execCommand('insertText', false, textArr);
```

![image](https://user-images.githubusercontent.com/18400730/210622313-70fdbdc5-8696-4e16-8698-80a6661c5ea5.png)

<br/>
처음 코드

## 새로운 문제
문제는 다음과 같이 코드를 사용하면 다음과 같이 프리티어가 적용되었다.

![image](https://user-images.githubusercontent.com/18400730/210622744-28f338bb-8e9c-468b-952d-63efa4b5228d.png)

<br/>

처음에 원인 분석을 notion에 insertText에 \n이 적용이 잘 안된다고 생각해서, \n을 기준으로 split하여 array 사이에 엔터를 치는 듯한 효과를 주는 exeCommand를 적용하기로 결심하였다.

```
  const textArr = makePrettier(selection).split('\n');
  textArr.forEach((text, index) => {
    document.execCommand('insertText', false, text);
    if (index > textArr.length - 3) return;
    document.execCommand('insertParagraph');
  });
```

## 또 다른 새로운 문제
원하는 결과가 나타났지만 두가지의 문제가 등장하였다.
1. Ctrl(cmd) + s 를 눌렀을 때, 적용할 프리티어 코드가 긴 경우 잠시 브라우저가 멈췄다.
2. Ctrl + z를 눌렀을 때, 프리티어 적용전이 아닌 이전 줄을 작성하기 이전 시점으로 되돌려졌다.

## 문제 원인 도출
우선 1번을 해결하기 위해서 코드가 긴 경우에 worker api를 이용하여 멀티스레드로 실행을 할까 고민을 하였다. 이를 시행하기 전에 시간이 걸리는 상황이 어느 경우인지 좀 더 
 디테일하게 확인하기 위하여, 붙여넣기를 제외한 부분을 멈추고 콘솔로 값을 출력하였다

### 문제 원인
붙여넣기를 제외하니 멈추던 현상이 없어진 것을 보아, 프리티어를 적용하는 것이 오래 걸린 것이 아니라 값을 붙여넣을 때 execCommand를 많이 사용했을 때 속도가 느려지는 것을 찾을 수 있었다.

## 다시 처음으로
검색을 해보니 엔터가 안되는 경우에는 \r\n을 이용하면 해결된다는 글을 읽고 적용하면서 알게된 것은 \n는 적용이 되지만 내가 기대한 것과 다르게 적용된다는 것을 알게되었다.(우선 처음위치로 되돌리는 \r는 도움이 안되었다.) 

### 처음 시도
\n을 \n\n으로 replace를 시켰다.
```
function HelloWorld({
  greeting = "hello",
  greeted = '"World"',
  silent = false,
  onMouseOver,
}) {
  if (!greeting) {
    return null;
  }


  // TODO: Don't use random in render
  let num = Math.floor(Math.random() * 1e7)
    .toString()
    .replace(/\.\d+/gi, "");

    
  return (
    <div
      className="HelloWorld"
      title={`You are visitor number ${num}`}
      onMouseOver={onMouseOver}
    >
      <strong>
        {greeting.slice(0, 1).toUpperCase() + greeting.slice(1).toLowerCase()}
      </strong>
      {greeting.endsWith(",") ? (
        " "
      ) : (
        <span style={{ color: "grey" }}>", "</span>
      )}
      <em>{greeted}</em>
      {silent ? "." : "!"}
    </div>
  );
}
```
프리티어가 원하는 모양과 거의 유사하게 변경되었지만, 문제는 프리티어의 문단이 한줄이 아니라 두줄로 바뀌는 것을 알 수 있었다.

### 해결책
\n는 \n\n, \n\n는 \n\n\n으로 바꾸어주면 된다는 것을 알게 되었다. 이를 해결하기 위해 \n이 1개 이상일 때 본인의 string에 \n을 한 개 더 붙이는 방식을 적용하였다.

```
  document.execCommand(
    'insertText',
    false,
    textArr.replace(/\n{1,}/gi, '$&\n').trim()
  );
```
이 방법을 사용하였더니, 위에 생겼던 두 가지의 문제가 모두 해결되었다.

