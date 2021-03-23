```
javax.servlet.ServletException: Circular view path [error]: would dispatch back to the current handler URL [/error] again. Check your ViewResolver setup! (Hint: This may be the result of an unspecified view, due to default view name generation.)
	at org.springframework.web.servlet.view.InternalResourceView.prepareForRendering(InternalResourceView.java:210) ~[spring-webmvc-5.3.4.jar:5.3.4]
	at ...
```

- https://stackoverflow.com/questions/18813615/how-to-avoid-the-circular-view-path-exception-with-spring-mvc-test
- https://www.baeldung.com/spring-circular-view-path-error
- https://stackoverflow.com/questions/36697663/circular-view-path-error-spring-boot/57165885

메시지를 잘 읽어보면 그냥 /error에 대한 페이지가 없어서 저렇게 에러페이지가 뜨는 것 같다. 그래서 /templates/error/400.html을 우선 만들어주면 해당 에러는 발생하지 않고, 작성한 커스텀 에러페이지가 뜬다.

그렇다면 진짜 원인을 알기위해서 디버그 수준을 더욱 낮춘다.

```
logging.level.org.springframework.web=DEBUG
logging.level.com=DEBUG
```

그리고 다시 질문하기 버튼을 클릭했을 때 아래와 같은 에러 메시지를 확인할 수 있다.