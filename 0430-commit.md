## ## 0430 commit 내용

### * 네비게이션바 수정 : blog - dropdown 생성 (_includes/navbar.html 파일 수정)
* blog 하위 페이지 : practice, theory

```
<div class="navbar-dropdown">
    <a class="navbar-item" href="{{ site.url }}{{ site.baseurl }}/theory/">THEORY</a>
    <a class="navbar-item" href="{{ site.url }}{{ site.baseurl }}/practice/">PRACTICE</a>
    </div>
```

### * practice 페이지 생성 위한 파일
* github.io/practice.md, _Layouts/practice.html

```
practice.md
---
title: Practice
layout: practice
permalink: /practice/
---
```
```
pracitce.html
---
layout: compress
---

<!DOCTYPE html>
<html>
  {% include head.html %}

  <body>
    {% include navbar.html %}

    <!-- Main Section -->
    <section class="hero is-fullheight">
      <div class="hero-body">
        <div class="container has-text-centered">
          <div class="section">
            <p class="subtitle is-uppercase has-text-weight-medium has-text-grey">
              Practice Categories
            </p>
          </div>

          <!-- Card List -->
          <div class="container" style="max-width: 700px; margin: 0 auto;">
            <a href="/practice/python">
              <div class="box mb-5">
                <h2 class="title is-size-4 has-text-left">Python</h2>
                <p class="has-text-left has-text-grey">
                  기초 문법과 데이터를 위한 파이썬 연습 모음
                </p>
              </div>
            </a>

            <a href="/practice/statistics">
              <div class="box mb-5">
                <h2 class="title is-size-4 has-text-left">Statistics</h2>
                <p class="has-text-left has-text-grey">
                  데이터 해석을 위한 통계 실습 정리
                </p>
              </div>
            </a>

            <a href="/practice/machinelearning">
              <div class="box">
                <h2 class="title is-size-4 has-text-left">Machine Learning</h2>
                <p class="has-text-left has-text-grey">
                  실전 프로젝트용 머신러닝 코드 모음
                </p>
              </div>
            </a>
          </div>
        </div>
      </div>
    </section>

    {% include footer.html %}
  </body>
</html>
```

***

### * practice 하위 폴더 위한 작업
* config.yml 수정 (collections:~)
* _layouts/ practice-category.html, practice-post.html 파일 생성
* practice 내 하위 폴더, 폴더 내 파일 생성 (테스트용)
> * 하위 폴더 : python, statistics, machinelearning
> * _practice 내 페이지 경로 설정을 위한 .md 파일 생성 : python.md, statistic.md, machinelearning.md
> * 하위 폴더 안 테스트용 파일 생성 : basic-syntax.md, hyphothesis-testing.md, linear-regression.md

```
configs.yml (주의사항: url, baseurl, title 바로 아래 설정)
collections:
  practice:
    output: true 
```
* _practice/python.md (statistics, machinelearning 모두 practice 하위 폴더들에 적용)
> * layout: practice-category 적용 목적

* _practice/python/basic-syntax.md (다른 하위 폴더 내 하위 콘텐츠들에도 모두 적용)
> * layout: practice-post 적용 목적
```
_practice
    python.md
    statistics.md
    machinlearning.md
    _python
        basic-syntax.md
    _statistics
        hyphotesis-testing.md
    _machonelearning
        linear-regression.md