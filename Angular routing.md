В приложении используется angular-route. 
В layout прописан ng-view, в который будут помещены view.

Правила описываются в файле js/app.js, в блоках when и имеют следующий вид: 

    $routeProvider.when("/workout/login", {
        controller: "LoginController",
        templateUrl: "/login.jade",
        resolve: {
	    "currentAuth": ["AuthCustom", function(AuthCustom) {
	        return AuthCustom.$waitForAuth();
	    }]
	}});

При переходе по URL /workout/login, в ng-view будет подгружен login.jade и использован LoginController. Инжект AuthCustom и вызов у него $waitForAuth() означает, что на текущей view будет проводиться аутентификация. Возможен вариант $requireAuth() - для view требуется аутентификация иначе будет редирект на view с $waitForAuth() (см: https://www.firebase.com/docs/web/libraries/angular/api.html#angularfire-user-authentication-and-management).

Если будет переход по url, который не описан в блоках when, сработает otherwise:

    $routeProvider.otherwise({redirectTo: "/workout/profile"}); 