### * practice 페이지 레이아웃 변경 위한 파일 수정 및 생성
* _layouts/practice.html 코드 수정

> 1.  박스 가로 길게 (column is-12으로 설정)
> 2. 박스 사이 간격 확보 (is-variable is-8로 여백 조정)
> 3. 제목과 설명 사이 간격 (style="margin-top: 0.75rem;")
> 4. 디자인 통일: blog 스타일과 동일하게 blogpage-heading.html, id="blog-card" 유지

```
---
layout: compress
---

<!DOCTYPE html>
<html>

{% include head.html %}

<body>
  {% include navbar.html %}

  <!-- Main Section -->
  <section class="hero is-fullheight" id="practice">
    <div class="hero-body">
      <div class="container">
        {% include blogpage-heading.html %}

        <div id="results-container"></div>

        <!-- Practice Cards Section -->
        <div class="columns is-multiline is-variable is-8" id="blog-card">
          {% assign practice_categories = site.data.practice-categories %}
          {% for item in practice_categories %}
            <div class="column is-12">
              <a href="{{ item.url }}">
                <div class="box" style="padding: 2rem;">
                  <h1 class="title is-size-4 has-text-left">{{ item.title }}</h1>
                  <div class="content has-text-grey has-text-left" style="margin-top: 0.75rem;">
                    {{ item.description }}
                    <hr class="has-background-grey">
                    <span class="has-text-grey">Go to → <span class="has-text-weight-semibold">{{ item.slug }}</span></span>
                  </div>
                </div>
              </a>
            </div>
          {% endfor %}
        </div>

      </div>
    </div>
  </section>

  {% include footer.html %}
</body>

</html>

```
* _data/practice-categories.yml 파일 생성 (추후 practice 내 박스 추가 생성 희망 시 수정 필요)
```
- title: Python
  slug: python
  url: /practice/python/
  description: 기초 문법과 데이터를 위한 파이썬 연습 모음

- title: Statistics
  slug: statistics
  url: /practice/statistics/
  description: 데이터 해석을 위한 통계 실습 정리

- title: Machine Learning
  slug: machinelearning
  url: /practice/machinelearning/
  description: 실전 프로젝트용 머신러닝 코드 모음

```