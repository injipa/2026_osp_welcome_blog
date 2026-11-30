---
layout: post
title: "상품 등록부터 상세 페이지까지: 이미지 업로드, DB 저장, 좋아요"
author: 이다은
type: Explanation
order: 2
---

> ✏️ 작성 중입니다. (이다은)

## 들어가며
<!-- 이 글에서 다룰 문제나 궁금증을 한두 문단으로 소개해 주세요. -->
이전 글에서는 상품 목록 페이지를 구현했다. 필터, 정렬, 페이지네이션까지 유용한 기능은 다 들어간 훌륭한 페이지이다. 하지만 페이지를 완성했다고해서 저절로 상품이 채워질까? 이번 글에서는 상품 등록 페이지에서 입력한 데이터가 서버를 거쳐 데이터베이스에 저장되고, 상품 상세 페이지에서 사용자에게 제공되는 과정을 설명한다. 또한 상품 이미지 업로드와 좋아요 기능이 어떻게 연결되는지 살펴본다.
## 본문
<!-- ⚠️ Jinja 코드(중괄호 템플릿)를 넣을 때는 README의 'Flask/Jinja 코드 넣을 때' 방법대로 raw 태그로 감싸 주세요. -->
<!-- 핵심 내용. 코드는 아래처럼 감싸면 색이 입혀져요.
```python
print("hello")
```
-->
상품을 등록하기에 앞서, 어떤 데이터를 저장하고 어떻게 처리할지 그 흐름을 정해야 한다.

```mermaid
flowchart TD
    A["상품 등록 페이지"] -->|POST| B["Flask: /result"]
    B --> C["이미지 파일 저장"]
    B --> D["Firebase: 상품 정보 저장"]
    D --> E["Flask: /detail/item_id"]
    E --> F["상품 상세 페이지"]
    F -->|AJAX| G["좋아요 API"]
    G --> H["좋아요 상태 갱신"]
    H --> F
```
상품 등록부터 상세 페이지까지의 기능은 데이터 입력, 저장, 조회라는 세 가지 단계를 중심으로 구성된다. 좋아요 기능은 조회된 상품에 대한 추가적인 사용자 상호작용을 제공한다.

## 3. 상품 등록 및 회원 정보 자동 입력

상품 등록 페이지에서는 상품명, 카테고리, 가격, 거래 장소, 상품 상태, 상세 설명 및 이미지를 입력받는다.
판매자 ID와 이메일은 회원가입 시 입력한 정보를 재사용하도록 구현하였다.

```html
<input type="text" id="seller_id" name="seller_id"
       value="{{ session['id'] }}" readonly>

<input type="email" id="email" name="email"
       value="{{ session['email'] }}" readonly>
```

Flask의 Session에 저장된 회원 정보를 Jinja2 템플릿을 통해 HTML에 전달한다. `readonly` 속성을 적용하여 사용자가 입력란의 값을 직접 수정하지 못하도록 제한하였다. 이를 통해 반복적인 입력을 줄이고 회원 정보와 상품 정보 사이의 일관성을 높일 수 있다.

## 4. 이미지 업로드 및 미리보기

상품 이미지 등록은 파일 선택과 드래그 앤 드롭 방식을 모두 지원한다. 사용자는 상품 등록을 완료하기 전에 선택한 이미지를 확인할 수 있다.

```javascript
previewUrl = URL.createObjectURL(file);

const image = document.createElement('img');
image.alt = '선택한 상품 사진';
image.src = previewUrl;

preview.replaceChildren(image);
count.textContent = '1 / 1';
```

`URL.createObjectURL()`은 선택한 파일을 브라우저에서 접근할 수 있는 임시 URL로 변환한다. 이를 이미지 요소의 `src`에 지정하면 서버에 파일을 전송하지 않고도 미리보기를 제공할 수 있다.

또한 JavaScript에서 이미지 형식과 크기를 검사하여 10MB 이하의 JPG 또는 PNG 파일만 선택할 수 있도록 제한하였다.

![상품 등록 페이지]({{ "/assets/images/item_registeration.png" | relative_url }})

## 5. Flask 서버와 Firebase 데이터 저장

이미지 파일과 일반 입력값을 함께 서버에 전달하기 위해 HTML Form에 `multipart/form-data`를 사용하였다.

```html
<form action="/result" method="POST"
      enctype="multipart/form-data">
```

상품 등록 버튼을 누르면 `/result` 경로로 POST 요청이 전달된다. 서버에서는 일반 입력값과 이미지 파일을 각각 `request.form`과 `request.files`를 통해 가져온다.

```python
file = request.files.get('picture')
filename = ''

if file and file.filename != '':
    filename = file.filename
    os.makedirs(app.config['UPLOAD_FOLDER'], exist_ok=True)
    file.save(os.path.join(app.config['UPLOAD_FOLDER'], filename))
```

이미지 파일 자체는 서버의 `static/images` 디렉터리에 저장한다. 이후 상품 정보와 이미지 파일의 경로를 데이터베이스에 전달한다.

```python
form_data = request.form.to_dict()
form_data['seller_id'] = session['id']

DB.insert_item(
    product_name,
    form_data,
    "static/images/" + filename
)
```

`insert_item()`은 상품 정보를 Firebase에 저장하는 역할을 담당한다. 판매자 ID는 서버에서 Session 값을 다시 지정하여 로그인한 회원의 ID가 저장되도록 한다.

이러한 구조에서는 이미지 파일과 상품 데이터를 분리하여 관리하고, 상품을 조회할 때 저장된 이미지 경로를 활용할 수 있다.

## 6. 상품 상세 페이지 구현

상품 상세 페이지는 상품의 고유 ID를 이용하여 해당 상품의 정보를 조회한다.

```python
@app.route("/detail/<item_id>")
def detail(item_id):
    item = DB.get_item_by_id(item_id)

    if item is None:
        return "상품을 찾을 수 없습니다.", 404

    return render_template(
        "item_detail.html",
        item=item,
        item_id=item_id,
        liked=DB.is_liked(item_id, session.get('id')),
        like_count=DB.get_like_count(item_id)
    )
```

URL을 통해 전달된 `item_id`를 기준으로 데이터베이스에서 상품을 검색한다. 검색한 상품 정보는 Jinja2 템플릿에 전달되며 상품명, 가격, 이미지, 판매자 정보 등의 동적 콘텐츠를 구성한다.

```html
<h2>{{ item.product_name }}</h2>
<div class="product-price">₩{{ item.price }}</div>
```

상품명 자체가 아닌 고유 ID를 이용하여 조회하므로 동일한 상품명을 가진 상품도 개별적으로 구분할 수 있다.

![상품 상세 페이지]({{ "/assets/images/item_detail.png" | relative_url }})

## 7. AJAX를 활용한 좋아요 기능

좋아요 기능은 페이지 전체를 새로고침하지 않고 사용자의 좋아요 상태와 총 좋아요 수를 갱신하도록 구성하였다.

```python
@app.route("/like/<item_id>", methods=['POST'])
def like(item_id):
    if not session.get('id'):
        return jsonify({"error": "login_required"}), 401

    liked = DB.toggle_like(item_id, session['id'])

    return jsonify({
        "liked": liked,
        "count": DB.get_like_count(item_id)
    })
```

서버는 로그인 상태를 확인한 후 상품 ID와 사용자 ID를 기준으로 좋아요 상태를 변경한다. 이미 좋아요를 누른 상품이라면 취소하고, 그렇지 않다면 좋아요를 추가한다.
처리 결과는 JSON 형식으로 반환하며, 클라이언트의 JavaScript에서 이를 활용해 하트 아이콘과 좋아요 수를 갱신한다.
이러한 AJAX 방식은 페이지 이동 없이 사용자 요청을 처리할 수 있어 자연스러운 사용자 경험을 제공한다.

## 정리
<!-- 배운 점, 다음에 할 일 -->
이번 프로젝트에서는 HTML, JavaScript, Flask, Firebase를 연결하여 상품 등록부터 조회 및 사용자 상호작용까지 이어지는 기능을 구성하였다.
특히 프론트엔드에서 입력받은 데이터가 서버를 거쳐 데이터베이스에 저장되고, 다시 웹 페이지에 출력되는 전체 과정을 이해할 수 있었다. 더 나아가면 이메일의 서버 측 검증을 추가하거나, SQL과 연동하는 작업을 거쳐 대규모의 데이터를 다룰 수 있다.
