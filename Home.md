DoRegister에서 dopost를 사용해 registerFrom.jsp에서 폼테그를 사용해 입력받은 회원가입 정보를 가져온 다음 이 정보들을 담은 Customer객체를 생성했습니다.
그 다음 CustomerService 객체를 생성하고 getInstance로 불러온 다음 CustomerInstance의 addCustomer를 사용하여 회원을 추가했습니다.
이 과정이 무사히 실행되었다면 Customer정보들과 함께 registerSuccess.jsp페이지로 넘어가게 됩니다.
registerSuccess페이지에서는 입력한 Customer정보들을 보여주고 go to homepage를 클릭하면 index페이지로 돌아가게 헀습니다.
로그인 창에서 로그인 했을때 회원가입할때 입력한 아이디와 비밀번호가 일치한다면 로그인이 성공했다는 메세지가 뜨게 됩니다.


