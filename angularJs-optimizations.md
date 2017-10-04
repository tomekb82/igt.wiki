
https://www.youtube.com/watch?v=7mUX_hL-0ns

## digest cycle

- user actions(ng-click, ng-model)

$scope.apply(), $scope.$digest()

$timoue, $interval

$ promises esolvance

$http resolvance

## watchers

{{}} bindings

$scope.$watch()

ng-show

filters

### making watch faster

- $scope.$watchCollection('someList, function(){}); - sprawdza tylko glowny poziom

- less watches
user ng-keyup='somemethod'

- pametaj o konczeniu watcherow w 

$scope.$on('$destroy', function(){
   //clean up

});

## ng-repeat

- use track by

ng-repeat= 'word in book' track by word.key

- ng-bind-html zamiast ng-repeat w liscie


## filters

- user] filter i controllers not in htmls

## one time binding

- execute at one, not updated

{{::$ctrl.title}}

ng-repeat = 'page in ::$crl.pages'

## $digest vs $apply

$digest - runs from rot scope

$apply - starts form current scope


## kompilacja bez debugu

$compilerProvider.debugInfoEnabled(false);

