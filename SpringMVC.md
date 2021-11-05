# Spring MVC.

1. Я узнал, что такое Spring, я знаю что такое DI/bean. Теперь я должен всю эту концепуию Spring'а навесить на сервлеты.
2. Сделать web-приложение использующее Spring.

MVC - паттерн, Model-View-Controller. С одной стороны это паттерн, с другой это подход к проектированию архетектуры системы.
Суть такого подхода: у меня есть model(те данные и логика), view(то, что видит пользователь) это обычные html-страницы.
И моя задача все это объединить/спроксировать с помощью Controller.
Controller - некий элемент системы, который отправляет клиенту view заполненую данными из model.

Итог: Есть БЛ, она отдает свои данные Controller. Controller соединяет данные с view и отдает дальше.

_SpringMVC - подфреймворк Spring'а/набор библиотек,которые позволяют строить MVC приложения с использованием концепции_
_Spring._

## -подключим зависимости Spring-mvc:
### 1. spring-webmvc
автоматически подключится:
1. spring-aop
2. spring-beans
3. spring-context
4. spring-core
5. spring-expression
6. spring-jcl
7. spring-web
8. spring-webmvc
### 1. javax.servlet-api
### 2. jstl - то что связано с тегами в JSP(for-each и тд)
### 3. spring-jdbc
### 4. postgresql
### 5. lombok

## -подключаюсь к БД
обычное подключение к БД PostgreSQL

## -создам модель User в папочке models. Это пользователь, который будет у меня в БД.
тк пока я пользуемся JDBC сделаю следующим образом, расставлю аннотации из lombok:
1. `@Data-генерация всех служебных методов,заменяет сразу команды @ToString,@EqualsAndHashCode,@Getter,@Setter,@RequiredArgsConstructor`
2. `@NoArgsConstructor-создания пустого конструктора`
3. `@RequiredArgsConstructor-создание конструктора включающего все final поля`
4. `@AllArgsConstructor-создание конструктора включающего все возможные поля`
5. `@Builder-реализация паттерна builder,@Singular – используется для объектов в единственном экземпляре (добавления элемента в коллекции и т.п.).`
* **Эти аннотации генерируют автоматически то, что мы писали руками.Делается это все при помощи Reflection Api.**
* _В java есть такие правила - есть класс у него есть поля к которым нужно писать getter/setter, те некие методы доступа для данных.Делается это для соблюдения Инкапсуляции и ООП подхода. И понятное дело городить кучу кода с шаблонным кодом-такое себе, и на помощь приходит библиотека Lombok._
* **Осталось только перечислить наши поля. И список машин.**

## -создам модель Car в папочке models. Это машина, которая будет у меня в БД.
* **добавлю те же аннотации и добавлю еще одну:**
1. `@ToString(exclude = "owner") - вывод toString() исключая наших пользователей.`
* **укажу владельца, которым будет наш User: **
User owner;

## -создам интерфейс CrudDao в папочке dao
**Это общий интерфейс для работы с данными. С базовыми методами для работы с БД в больших системах.**



## -создам интерфейс UsersDao в папочке dao
**Это интерфейс дополняющий CrudDao дополнительным методом.**


## -создам класс UsersDaoJdbcTemplateImplementation в папочке dao
* ### **класс который реализует методы Crud. Это реализация с помощью JdbcTemplate'а.**
* _JdbcTemplate - это класс из Spring-jdbc, который позволяет отпраялть запросы шаблонным оброзом к БД,чтобы вытащ_ить данные.
* ### в нем есть:
 ` private Map<Long, User> usersMap = new HashMap<>(); - позволяет вытащить пользователя по id.`
* ### **в нем есть необходимые запросы к БД.**
* ### **Есть RowMapper, которы получает пользователя с машинами и раскидывает его в userMap.**
* _RowMapper<> - специальный объект/функциональный интерфейс, которы отображает строки ResultSet, которые пришли из БД_
_в объекты Java.Но можно этим делом не заниматься и просто подключить Hibernate(он за нас делает эти вещи сам)._
* ### **на вход(в конструкторе) принимает DataSource.**

## -для проверки работы создам в папочке app класс Main
* **Создам объект класса DriverManagerDataSource(из библиотеки org.springframework.jdbc.datasource) и сложим в него**
* **все нужные параметры для подключения к БД:**

1. `dataSource.setDriverClassName("наш драйвер");`
2. `dataSource.setUsername("имя БД");`
3. `dataSource.setPassword("пароль от БД");`
4. `dataSource.setUrl("URL БД");`

* **передам dataSource в конструктор, где требуется dataSource:**
> UsersDao usersDao = new UsersDaoJdbcTemplateImplements(dataSource);
* **вызову метод findAll(), который возвращает список(List<User>) пользователей:**
> List<User> users = usersDao.findAll();
* **результат выполнения выведем на экран:**
> System.out.println(users); 
* **все выведется отлично тк мы использовали `@Data`, которая переопределяет в User метод `toString()`.**
* **Но у меня вылетает ошибка, тк у User'а список машин `toString()` заходит в Car, пытается вывести машины а у машины есть**
**owner. Я добаляю `@ToString(exclude = "owner")` в классе Car.**

# НАЧНЕМ НАВЕШИВАТЬ MVC

## -создаем папочку webapp-->WEB-INF-->web.xml
* _web.xml - дескриптор развертывания, он говорит контейнеру `Servlet(TomCat)` как нужно разворачивать приложение.Раньше я здесь настраивал servlet, потом эта проблема решилась аннотацией `@WebServlet(/URL)`. Но сейчас мне нужно будет здесь настроить `DispatcherServlet`, тк доступа к нему я не имею(не могу повесить аннотацию)._
* _DispatcherServlet - то, что принимает все запросы на вход и раздает дальше,единая точка входа в мое приложение._
### описываю сервлет(даю ему имя):
`<servlet-name>dispatcher</servlet-name>`
### пишу что это за класс,откуда он должен придти:
`<servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>`
### создаю servlet-mapping даю имя:
`<servlet-name>dispatcher</servlet-name>`
### на какие URL он будет распростроняться-на все(/):
`<url-pattern>/</url-pattern>`
* _DispatcherServlet - это класс, который был встроен в Spring, те это его собственный Servlet, который принимает запросы и раздает_
_дальше.Он mapping на все URL, он обрабатывает все запросы,которые поступают на наш корень._
### Общий вид:  
*     <servlet>
*         <servlet-name>dispatcherServlet</servlet-name>
*         <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
*     </servlet>
*       <servlet-mapping>
*            <servlet-name>dispatcherServlet</servlet-name>
*            <url-pattern>/</url-pattern>
*       </servlet-mapping>

* _DispatcherServlet-не просто так сервлет, он умеет рабоать со Spring context.xml. Это такой servlet, который умеет анализировать_
_контекст Spring._

## -в WEB-INF создаю файл dispatcher-servlet.xml
* **это spring config файл. Здесь будем описывать bean'ы.**
* **Почему применяем именно конфигурацию xml, а не java-code-config. Подключение к БД мы можем часто костомизировать/менять**
**и тд.По этому удобно когда конфигурация подключения к БД вынесена в файл, который не нужно компилировать.**
### создадам bean на dataSource:
`<bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource"/>`
### передадим ему настройки: у DriverManagerDataSource есть getter/setter на поля их передадим в настройках
1. `<property name="driverClassName" value="org.postgresql.Driver"/>`
2. `<property name="username" value="postgres"/>`
3. `<property name="password" value="******"/>`
4. `<property name="url" value="jdbc:postgresql://localhost:*****/*****"/>`
* **ТЕ я создали bean класса `DataManagerDataSource` и передал в него все наши настройки для подключения к БД,до этого мы**
**создавали класс с этими настройками в `папочке app` в `классе Main`.**
### Этот bean мы подставим в UsersDaoJdbcTemplateImplements.
* **В этом классе есть конструктор, который принимает DataSource. И я могу в dispatcher-servlet.xml описать bean UsersDaoJdbcTemplateImplements и передать в конструктор bean DataManagerDataSource.** 
* **Но могу сделать это более навороченно. Сверху конструктора UsersDaoJdbcTemplateImplements ставим аннотацию `@Autowired`.**
* _@Autowired - позволит автоматически в конструктор(UsersDaoJdbcTemplateImplements) передать bean DataManagerDataSource._
### Но чтобы это работало, наш класс UsersDaoJdbcTemplateImplements тоже должен быть bean.
* **Чтобы его не описывать в `dispatcher-servlet.xml` мы ставим `@Component` над классом.**
* **И в dispatcher-servlet.xml добавим component-scan:**
`<context:component-scan base-package="ru.folder"/>`
* **он будет сканировать все наши папочки и искать нужные аннотации.В том числе и bean UsersDaoJdbcTemplateImplements.**
* **Итог:**
1. **Spring смотрит наши объекты(component-scan)-->**
2. **видит @Component и создает на ее основе bean-->**
3. **видит у конструктора `@Autowired`-->**
4. **видит у конструтора аргумент DataSource(интерфейс) ищет для него подходящий bean `DriverManagerDataSource` который я**
5. **создал в dispatcher-servlet.xml и подставляет его.**


# CONTROLLER
* _-обычный Servlet, просто работающий внутри инфро-структуры Spring.HttpServlet не может так тесно интегрироваться со Spring,_
_по-этому я использую не обычный HttpServlet, а заменю его на DispatcherServlet(который принимает все запросы и работает_
_со Spring)._
* **Controller-интерфейс у которого есть один метод:**
`ModelAndView handRequest(HttpServletRequest request, HttpServletResponse response){}`
* **единственное отличее от HttpServlet - возвращаемый тип ModelAndView.**
* **я так же имплементируем Controller и реализуем его метод.**

# Рассмотрю как работает концепция MVC:
1. поступает запрос на DispatcherServlet(он принимает все запросы на /что то там). Когда в него попал request, он ищет
Controller подходящий под запрос(Controller'ов обычно много).Каждый Controller отвечает на свой URL.
2. DispatcherServlet отпраялет запрос в HandlerMapping.HandlerMapping говорит "имя" нужного Controller.
3. DispatcherServlet отпраляет request в нужный Controller, Controller заполняет данными объект model&view и отдает его
в DispatcherServlet.
4. DispatcherServlet загружает нужную view в ViewResolver, ViewResolver заполняет данными и отвечает.
5. DispatcherServlet отправляет model в полученную view, там все это объединяется и отдается response.
view - обычная JSP-страница.

## в webapp создадим папочку jsp в ней создадим файлик users.jsp.
## в webapp создадим папочку css в ней создадим файлик style.css.
`<mvc:resources mapping="/css/styles.css" location="/css"/>`
**указываю в dispatcher-servlet чтобы был виден ресурс.**

## -создам папку controllers, в нем будет класс UsersController.
### включим в наш класс UsersDao:
> @Autowired
> private UsersDao usersDao;
* **те класс UsersDaoJdbcTemplateImplements, который был описан отдельно.Просто подключился в наш класс UsersController.**
* _UserDao - является контрактом, который реализуется в классе UsersDaoJdbcTemplateImplements, и служит нашей прослойкой._
_Во время компиляции он создаст bean UsersDaoJdbcTemplateImplements и подставит в класс UsersController.Тк у нас только_
_одна реализация UsersDao, то он не запутается и подставит именно нужный мне класс UsersDaoJdbcTemplateImplements._
### реализую Controller:
@Override
public ModelAndView handleRequest(HttpServletRequest request, HttpServletResponse response) throws Exception {
        if (request.getMethod().equals("GET")) { //если запрос "GET"
         List<User> userList = usersDao.findAll(); //ищем наших пользователей

          ModelAndView modelAndView = new ModelAndView(); //создаем объект Model and View
          modelAndView.setViewName("users"); //указываем имя view(users.jsp)
          modelAndView.addObject("usersFromServer", userList);//положил во view саму model
          return modelAndView;
        }
### создаю bean UsersController, который будет реагировать на указанный URL:
`<bean id="/users" class="ru.folder.controllers.UsersController"/>`
* **те я через dispatcherServlet.xml говорю, что bean UsersController имеет id="/users".Потому что dispatcherServlet**
* **умеет по id bean определять на какой URL нужно смапить этот Controller.**

!!!!!!!При компиляции будет ошибка.Она связана с тем, что нужно проверить настройки ViewResolver.Когда DispatcherServlet
получает имя view от Controller, он в ViewResolver спрашивает саму view. А я и не создавал ViewResolver.И по этому он не
знает какую view ему отдать.!!!!!!!

# НАСТРОИМ VIEW RESOLVER
1. в dispatcher-servlet.xml создадим bean:
`<bean id="viewResolver" class="org.springframework.web.servlet.view.InternalResourceViewResolver"/>`
* **InternalResourceViewResolver-по внутренним ресурсам будет искать**
2. настроим параметры:
`<property name="prefix" value="/jsp/"/>` //где будет искать
`<property name="suffix" value=".jsp"/>` //тип файла
* **он смотрит в UserController имя view: /jsp/view.jsp**

# HANDLER MAPPING
_-это интерфейс, который может быть имплементирован объектами, которые проводят отображения между запросами и объектами,_
_которые их обрабатывают(запросы).Смотрит какой URL и подберает нужный Controller._
**По умолчанию включено две реализации Handler Mapping:**
1. BeanNameUrlHandlerMapping - определяет по названию bean, сканирует название bean и находит нужный Controller.
находит в dispatcher-servlet.xml:
* `<bean id="/users" class="ru.folder.controllers.UsersController"/>`
* требуется имплементирование Controller и реализация метода:
`ModelAndView handlerRequest(HttpServletRequest request, HttpServletResponse response){}`
3. RequestNameUrlHandlerMapping - он работает на уровне аннотаций `@RequestMapping("/users")`

## создам в папке controllers класс UsersControllerRequestNameUrlHandlerMapping.
### 1. укажу у него `@RequestMapping("/URL")`.
### 2. или могу внутри класса указать над методом `@RequestMapping(path = "/users1", method = RequestMethod.GET)`
### 3. создам метод на получение всех User:
> @RequestMapping(path = "/users1", method = RequestMethod.GET)
> public ModelAndView getAllUsers(){}
* **Теперь я не обязаюсь реализовывать:**
`ModelAndView handlerRequest(HttpServletRequest request, HttpServletResponse response){}`
* **теперь я могу хоть миллион методов сделать в моем Controller и каждый будет реагировать на свой URL.**
### подключу UsersDaoJdbcTemplateImplements:
> @Autowired
> UsersDao usersDao;
### и реализую метод `getAllUsers()` - код будет аналогичен как и в прошлом `UsersController`.
### чтобы DispatcherServlet узнал, что у меня есть такой Controller, повешу на UsersControllerRequestNameUrlHandlerMapping: `@Controller`.
### при указании @Controller возникает не значительня ошибка(можно делать и так).
* @Autowired пишет-Field injection is not recommended, чтобы не было такого могу проинициализировать через конструктор.
### чтобы Controller был виден в dispatcher-servlet укажу:
`<mvc:annotation-driven/>`
Говорю что он должен работать на аннотациях.(Что у нас есть Controller и на аннотациях).
### аргументом в наш метод я могу засунуть запрос:
`public ModelAndView getAllUsers(@RequestParam("first_name") String firstName){}`
@RequestParam("first_name") String firstName - параметр, который в URL после вопросительного знака(?)
### напишем такую реализацию:
@RequestMapping(path = "/users1", method = RequestMethod.GET)
    public ModelAndView getAllUsers(@RequestParam("first_name") String firstName){
        List<User> userList = null;

        if (firstName != null){ //если имя указано
            userList = usersDao.findAllByFirstName(firstName); //выведем данного пользователя
        } else {
            userList = usersDao.findAll(); //в противно случае выведем всех пользователей
        }
        ModelAndView modelAndView = new ModelAndView();
        modelAndView.setViewName("users");
        modelAndView.addObject("usersFromServer", userList);

        return modelAndView;
    }
* **по умолчанию стоит required = true, те введение этого параметра обязательно. изменим на false:**
`public ModelAndView getAllUsers(@RequestParam("first_name", required = false) String firstName){}`
### допустим у нас есть такой URL:
`GET /users1/2/friends?age=34`
* **метод method = RequestMethod.GET**
* **запрос - получить всех друзей 2 пользователя которым 34 года.**
### получим пользователя под id = 2:
@RequestMapping(path = "/users/{user-id}", method = RequestMethod.GET)
public ModelAndView getUserById(@PathVariable("user-id") Long userId){
    Optional<User> userCandidate = usersDao.find(userId);//отпраляем запрос на поиск user по id
    ModelAndView modelAndView = new ModelAndView();
    modelAndView.setViewName("users");
    if (userCandidate.isPresent()) { //если наш user существует
        modelAndView.addObject("usersFromServer", Arrays.asList(userCandidate.get()));//то добавляем его на страничку в виде списка
        //тк в JSP указано в виде списка.
        }
    return modelAndView;
    }
@PathVariable-цепляет 2 из URL.
### реализуем метод `public Optional<User> find(Long id);` :
public Optional<User> find(Long id) {
  Map<String, Object> params = new HashMap<>(); //мапа параметра
  params.put("id", id); //кладем этот параметр
  List<User> result = namedParameterJdbcTemplate.query(SQL_SELECT_BY_ID,params, userRowMapperWithoutCars); //отправляем запрос
  if (result.isEmpty()) { //если список пустой то
       return Optional.empty();//возвращает необязательный пустой элемент(те список будет пустой)
  }
  return Optional.of(result.get(0));
}
запрос отпраляем через - namedParameterJdbcTemplate и добаляем этот параметр.
!!!!ПОМИМО `JdbcTemplate` ЕСТЬ  NamedParameterJdbcTemplate ЭТО АНАЛОГ `JdbcTemplate`,НО `ОН ПОЗВОЛЯЕТ ВМЕСТО ? ПИСАТЬ :id`!!!!
наш запрос так выглядит понятнее!!!!

# ЧТО ЕЩЕ УМЕЮ ДЕЛАТЬ!
## создадим папочку forms и в ней класс UserForm.
### создадим в нем поля
### повесим `@Data`
### в JSP-файле добавляем формочку:
<div class="form-style-2">
    <div class="form-style-2-heading">
        Please Sign up!
    </div>
    <form method="post" action="/users1"> //здесь будет post-запрос на /users1
        <label for="first_name">First Name
            <input class="input-field" type="text" id="first_name" name="firstName">
        </label>
        <label for="last_name">Last Name
            <input class="input-field" type="text" id="last_name" name="lastName">
        </label>
        <input type="submit" value="Add user">
    </form>
</div>
### теперь в `UsersControllerRequestNameUrlHandlerMapping` такой запрос обработаем:
@RequestMapping(path = "/users1", method = RequestMethod.POST) //POST-запрос тк мы отпраляем данные.
    public String addUser (UserForm userForm){
        System.out.println(userForm);
        User newUser = User.from(userForm);//добавленный метод(смотреть ниже)
        usersDao.save(newUser); //и этого нового User мы сохраним.
        return "redirect:/users1"; //я сделал редирект на этот же запрос
    }
* **я указал в параметре Java-класс и автоматически с формы данные сконвертировались в Java-класс.**
* **под капотом в dispatcherServlet пришли парметры запроса(firstName, lastName) он смотрит в парметре на java-класс в котором**
**есть такие же поля, берет соединяет(setter'ы же есть).**
### создадим метод from() в классе User:
public static User from(UserForm userForm){
        return User.builder()
                .firstName(userForm.getFirstName())
                .lastName(userForm.getLastName())
                .build();
    }
### реализую метод `public void save(User model);` :
public void save(User model) {
        Map<String, Object> params = new HashMap<>(); //создали мапу String - параметры VALUES(:firstName :lastName)
        params.put("firstName", model.getFirstName()); //у user берем firstName
        params.put("lastName", model.getLastName()); //у user берем lastName
        namedParameterJdbcTemplate.update(SQL_INSERT_USER, params);//отпраялем запрос и наши  параметры.
    }

***
# ИТОГ:
* **Концепция SpringMVC предоставляет две вещи:**
1. DispatcherServlet
2. Controller - позволяют смапить на каждый метод опередленный URL

**Это я занимался фронтом.В следующем проекте рассмотрю кое что новенькое - SpringDataJpa.**




