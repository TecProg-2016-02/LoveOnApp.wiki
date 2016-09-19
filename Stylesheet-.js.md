Welcome to the LoveOnApp wiki!

#LoveOn - Stylesheet

<a name="summary1"></a>
<a name="summary2"></a>
<a name="summary3"></a>
<a name="summary4"></a>
<a name="summary5"></a>
<a name="summary6"></a>
<a name="summary7"></a>

This document is a set of code conventions to be used in the LoveOnt.

### Summary
1. [Naming Conventions](#head1)<br />
2. [Indentation](#head2)<br />
3. [File Organization](#head3)<br />
4. [Commentaries](#head4)<br />
5. [Declarations](#head5)<br />
6. [Instructions](#head6)<br />
7. [Good Practice](#head7)<br />
7. [Exceptions](#head8)<br />

<a name="head1"></a>
### 1. Naming:
###### [Summary](#summary1)

**1.1.** Use camelCase to name attributes.

```Java
// good example 
var roomId = Math.floor(Math.random() * 5000001);

// bad example
var roomid = Math.floor(Math.random() * 5000001);
```

**1.2.** Use camelCase to name methods and parameters.

```Java
// good example 
$scope.submitAddMessage = function() {
    $rootScope.messagesObj.$add({
      created_by: this.username,
... }

// bad example
$scope.submitaddmessage = function() {
    $rootScope.messagesObj.$add({
      created_by: this.username,
...
}
```

**1.3.** The method name should represent what it does, using a verb.

```Java
// good example 
$scope.allLocations = function() {

```

**1.4.** Use meaningful names to naming attributes. Abbreviations should not be used.

```Java
// good example 


// bad example

```

**1.5.** There should be no attributes names with just one character, like a, b, c. Except the character i in loopings.

```Java
// good example 


// bad example

```

**1.6.** Contants should be written in SCREAMING_SNAKE_CASE.

```Java
// good example 
$scope.pageSize = $scope.currentPage * DEFAULT_PAGE_SIZE_STEP;

```

**1.7.** Treat acronyms as words.

```Java
// good example 


// bad example

```

<a name="head2"></a>
### 2. Formatting:
###### [Summary](#summary2)

**2.1.** Use TAB to indent, with size 4.

```Java
// good example 
  $scope.closeModal = function() {
      $scope.modal.hide();
  };

// bad example
  $scope.closeModal = function() {
  $scope.modal.hide();
  };
```

**2.2.** Use a blank line to separate logic groups.

```Java
// good example 
$scope.createRoom = function(roomId) {
    if (!roomId) return;

    // $rootScope.roomId = roomId;
    $scope.rooms.$add({
      id: roomId,
      slug: roomId.split(/\s+/g).join('-')
    });

    // $location.path('/rooms/' + roomId);
    console.log($scope.rooms);
  };

// bad example
$scope.createRoom = function(roomId) {
    if (!roomId) return;
    // $rootScope.roomId = roomId;
    $scope.rooms.$add({
      id: roomId,
      slug: roomId.split(/\s+/g).join('-')
    });
    // $location.path('/rooms/' + roomId);
    console.log($scope.rooms);
  };
```

**2.3.** Lines should have less than 100 characters.

```Java
// good example 


// bad example

```

**2.4.** The opening brace must be in the same line of the function, loops or conditional structure, and the closing brace must be in a level behind the code.

```Java
// good example 
 var scrollBottom = function() {
    // Resize and then scroll to the bottom
    $ionicScrollDelegate.resize();
    $timeout(function() {
      $ionicScrollDelegate.scrollBottom();
    });
  };

// bad example
  var scrollBottom = function() 
 {
    // Resize and then scroll to the bottom
    $ionicScrollDelegate.resize();
    $timeout(function() 
    {
      $ionicScrollDelegate.scrollBottom();
    });
  };
```

**2.5.** There should be spaces around operators, comparators, =, : and ?.

```Java
// good example 
  if ($scope.messages.length) {
      loaded = true;
    }
// bad example
  if ($scope.messages.length){
      loaded=true;
    }
```

**2.6.** There should be no spaces after (, [ and before ), ].

```Java
// good example 
$scope.rightButtons = [
   {
      type: 'button-energized',
... }

// bad example
$scope.rightButtons=[
    {
      type: 'button-energized',
... }
```

<a name="head3"></a>
### 3. Comments:
###### [Summary](#summary3)

**3.1.** The comments should have the same indentation as the code.

```Java
// good example 
  var scrollBottom = function() {
    // Resize and then scroll to the bottom
    $ionicScrollDelegate.resize();
    $timeout(function() {
      $ionicScrollDelegate.scrollBottom();
    });
  };

// bad example
  var scrollBottom = function() {
  // Resize and then scroll to the bottom
    $ionicScrollDelegate.resize();
    $timeout(function() {
      $ionicScrollDelegate.scrollBottom();
    });
  };
```

**3.2.** The comments should start with uppercase.

```Java
// good example 
function setOptions(srcType) {
      var options = {
        // Some common settings are 20, 50, and 100
        quality: 50,
... }

// bad example
function setOptions(srcType) {
      var options = {
        //some common settings are 20, 50, and 100
        quality: 50,
... }
```

**3.3.** The comments should be written in the language used in the code.

**3.4** File header
```Java
// example
/*
 * File: 
 * Purpose: 
 * Notice: 
 */
```
<a name="head4"></a>
### 4. Good Practices:
###### [Summary](#summary4)

**4.1.** Use constants instead of fixed numbers and strings in the code.

```Java
// good example 
$ionicPlatform.ready(function() {

       var posOptions = {
           enableHighAccuracy: true,
           timeout: 3000,
           maximumAge: 0
... }
```

<a name="head5"></a>
### 5. Exceptions:
###### [Summary](#summary5)

**5.1.** Exceptions should not be ignored.

**5.2.** Generic exception should not be catched.