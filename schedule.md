---
layout: default
title: Course Materials
mathjax: true
nav_order: 2
---

{% assign lecture_one_day = "Monday" %}
{% assign lecture_one_time = "4pm" %}
{% assign lecture_one_room = "PHYS G.42" %}

{% assign lecture_two_day = "Tuesday" %}
{% assign lecture_two_time = "10am" %}
{% assign lecture_two_room = "PHYS G.42" %}

{% assign lab_day = "Thursday" %}
{% assign lab_time = "4pm" %}
{% assign lab_room = "MVB 2.11/1.15" %}

## :date: Week by Week

Links to the problem sheets and their solutions will appear here as the unit progresses.

Each week there will be exactly one problem sheet.  This is a 20cp unit, so you should expect to spend about a third of your week working on these problem sheets (2 hours of which will be working on them in the lab).


<table class="schedule">
  <thead>
    <tr> 
      <th style="text-align:center">University<br>Week</th>
      <th style="text-align:center">{{ lecture_one_day }} Lecture <br><span style="font-weight:normal;font-style:italic">({{ lecture_one_room }}, {{lecture_one_time}})</span></th>
      <th style="text-align:center">{{ lecture_two_day }} Lecture<br><span style="font-weight:normal;font-style:italic">({{ lecture_two_room }}, {{ lecture_two_time }})</span></th>
      <th style="text-align:center">{{ lab_day }} Lab<br><span style="font-weight:normal;font-style:italic">({{ lab_room }}, {{ lab_time }})</span></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="5" style="text-align:center">Welcome Week</td>
    </tr>
{% for calendar_week in (1..12) %}
  {% if calendar_week <= 6 %}
    {% assign logical_week = calendar_week %}
  {% else %}
    {% assign logical_week = calendar_week | minus: 1 %}
  {% endif %}
  {% if calendar_week == 6 %}
    {% assign qns_path = "/questions/rev6.pdf" %}
    {% assign ans_path = "/answers/rev6.pdf" %}
    {% assign qns = site.static_files | where: "path", qns_path | first %}
    {% assign ans = site.static_files | where: "path", ans_path | first %}
    <tr>
      <td colspan="5" style="text-align:center">
        Revision Week 
          {% if qns %}
            (Syntax Revision <a href="{{ qns_path | remove_first: "/" }}" target="_blank">qns</a>
              {% if ans %}
                / <a href="{{ ans_path | remove_first: "/" }}" target="_blank">ans</a>
              {% endif %}
            )
          {% endif %}
      </td>
    </tr>
  {% elsif calendar_week == 12 %}
    {% assign qns_path = "/questions/rev12.pdf" %}
    {% assign ans_path = "/answers/rev12.pdf" %}
    {% assign qns = site.static_files | where: "path", qns_path | first %}
    {% assign ans = site.static_files | where: "path", ans_path | first %}
    <tr>
      <td colspan="5" style="text-align:center">
        Revision Week 
          {% if qns %}
            (Semantics and Computability Revision <a href="{{ qns_path | remove_first: "/" }}" target="_blank">qns</a>
              {% if ans %}
                / <a href="{{ ans_path | remove_first: "/" }}" target="_blank">ans</a>
              {% endif %}
            )
          {% endif %}
      </td>
    </tr>
  {% else %}
    <tr> 
    {% assign lec_one_idx = logical_week | minus:1 | times:2 %}
      <!-- University week number -->
      <td style="text-align:center">Week {{ calendar_week }}</td>
      <!-- Lecture 1 -->
      <td style="text-align:center"> 
      {% if site.data.lectures[lec_one_idx] %}
        {% assign lec = site.data.lectures[lec_one_idx] %}
        {% if lec.link %}
          <a href="{{ lec.link }}" target="_blank">{{ lec.title }}</a>
        {% else %}
          {{ lec.title }}
        {% endif %}
      {% endif %}
      </td>  
      <!-- Lecture 2 -->
      <td style="text-align:center">
    {% assign lec_two_idx = logical_week | minus:1 | times:2 | plus:1 %}
    {% if site.data.lectures[lec_two_idx] %}
        {% assign lec = site.data.lectures[lec_two_idx] %}
        {% if lec.link %}
          <a href="{{ lec.link }}" target="_blank">{{ lec.title }}</a>
        {% else %}
          {{ lec.title }}
        {% endif %}
      {% endif %}
      </td>
      <!-- Lab -->
      <td style="text-align:center">
    {% capture qns_name %}/questions/sheet{{ calendar_week }}.pdf{% endcapture %}
    {% capture ans_name %}/answers/sheet{{ calendar_week }}.pdf{% endcapture %}
    {% assign qns = false %}
    {% assign ans = false %}
    {% for static_file in site.static_files %}
      {% if static_file.path == qns_name %}
        {% assign qns = true %}
      {% endif %}
      {% if static_file.path == ans_name %}
        {% assign ans = true %}
      {% endif %}
    {% endfor %}
    {% if qns %}
        <a href="{{ qns_name | remove_first: "/" }}" target="_blank">qns</a>  
    {% endif  %}
    {% if ans %}
        / <a href="{{ ans_name | remove_first: "/" }}" target="_blank">ans</a>  
    {% endif %}
      </td>
    </tr>
  {% endif %}
{% endfor %}
  </tbody>
</table>

## Revision Material

The following are practice papers based on previous year's exams.
Note that in 2024 the exam was three hours, not the two hours that it will be this year.  Note that the course material has changed slightly over the years.  For example, last year the semantics part studied _strongest postcondition_ rather than _weakest precondition_; consequently you will not be equipped to solve Q2(c) part ii of the 2025 Winter Paper. 

__Note!__

Since last year there are a few changes in the semantics section that is useful to be aware of:

  - The syntax of While has changed to use curly braces, i.e. from $$\mathsf{if}\ e\ \mathsf{then}\ S_1\ \mathsf{else}\ S_2$$ to $$\mathsf{if}\ e \{ S_1 \}\ \mathsf{else}\ \{ S_2 \}$$ and likewise $$\mathsf{while}\ e\ \mathsf{do}\ S$$ is replaced by $$\mathsf{while}\ e\ \{ S \}$$. 

  - We now use weakest pre-condition (WP) as opposed to the dual concept of the strongest post-condition (SPC) in previous years. To make sense of previous papers based on this:
    - For the 2024 practice paper 2c, the invariant $$I := n = a + bq$$ is proven via the weakest precondition $$\mathsf{WP}(S, I) = n = (a - b) + b(q + 1)$$ which then follows from $$I \andop b <= a$$.
    - For the 2025 winter paper 2c, instead of calculating the strongest post-condition, you can instead consider calculating the weakest pre-condition for the post-condition $$\mathsf{false}$$ (i.e. invert the question and answer).

  - The final change is that we won't have the inference rules for Hoare triples in this year's appendix (only the definition of the triple). However, remember you can bring in a sheet of notes....

 * 2024 Practice Paper: [Questions](papers/2024-practice.pdf), [Solutions](papers/2024-practice-solutions.pdf)
 * 2024 Winter Paper: [Questions](papers/2024.pdf), [Solutions](papers/2024-solutions.pdf)
 * 2025 Winter Paper: [Questions](papers/2025.pdf), [Solutions](papers/2025-solutions.pdf)
 
