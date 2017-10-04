### digest cycle

- user actions(ng-click, ng-model)

$scope.apply(), $scope.$digest()

$timoue, $interval

$ promises esolvance

$http resolvance

### watchers

{{}} bindings

$scope.$watch()

ng-show

filters

### making watch faster

- $scope.$watchCollection('someList, function(){}); - sprawdza tylko glowny poziom

- less watches


- use

### ng-repeat

- use track by

ng-repeat= 'word in book' track by word.key

- ng-bind-html zamiast ng-repeat w liscie


### filters

- user] filter i controllers not in htmls

### one time binding

- execute at one, not updated

{{::$ctrl.title}}

ng-repeat = 'page in ::$crl.pages'

