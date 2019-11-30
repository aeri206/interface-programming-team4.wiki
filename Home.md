안녕하세요. 서버관련 api 설명글입니다.

1. 상위 50개 상품정보

    http://cbadrama.kr/api/products/
    * 상품 50개의 정보를 전달합니다.
    * name : 상품명
    * product_id : 상품인덱스
    * img_url : 상품이미지 url
    * category : 상품카테고리 인덱스

2. 상품 상세 정보

    http://cbadrama.kr/api/products/(상품인덱스)
    * 상품 상세정보를 전달합니다.
    * http://cbadrama.kr/api/products/142

3. 카테고리 전체 정보

    http://cbadrama.kr/api/products/category/
    * 카테고리들 전부의 데이터를 전달합니다
    * category_id : 상품카테고리 인덱스
    * category : 카테고리명

4. 카테고리에 속한 상품 데이터들

    http://cbadrama.kr/api/products/category/(카테고리 인덱스)
    * 카테고리에 속한 상품들의 데이터를 전달합니다.
    * http://cbadrama.kr/api/products/category/4