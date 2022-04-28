//Roleaccess.js

<div class="container_body" ng-controller="dashboardCtrl" ng-intro-options="IntroOptions" ng-intro-method="CallMe" ng-init="init()">
    <div viewer-menu></div>
    <div class="clear"></div>
    <div class="dash_main">
        <div class="jumbotron vertical-center">
            <div class="container dash_wrapper">
                <div class="view-final-cls text-center dashboradbutton">
                    <a ng-click="ShowFinalRepairOrderReport()" class="btn btn-success btn-small">View Final Invoice</a>
                    <a id="btnfleet" href="#/FleetAccount" class="btn btn-success btn-small">View Fleet Account</a>
                </div>
            </div>
        </div>
    </div>   
</div>

//factories

MaccoApp.factory("MaccoAppFactory", function ($http, $rootScope, $modal, $location) {
    var factory = {};
    //var apiURL = "/WebApi/";
    //var apiURL = "http://localhost:64979/WebApi";
    var apiURL = "http://localhost:81/Macco.WebAPI/";
    MaccoApp.popupVisible = false;

    factory.doLogin = function (params, callback) {
        $http({
            url: apiURL + "api/Auth/Post",
            method: "POST",
            data: $.param(params),
            headers: { 'Content-Type': 'application/x-www-form-urlencoded', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);

        }).error(function (data, status, headers, config) {
            //factory.handleErrors(status, data);
            callback(data, status);
        });

    };


    factory.doLogout = function () {
        docCookies.removeItem('token');
        docCookies.removeItem('userName');
        $location.url('/login');
    };
    factory.GetsearchFilter = function (param, callback) {
        $http({
            url: apiURL + "api/SearchFilter/GetResult",
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    };

    factory.getSyncUser = function (callback) {
        $http({
            url: apiURL + "api/SyncUser/GetSyncUserResult",
            method: "GET",
            params: {},
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    };

    factory.GetSyncUserShop = function (param, callback) {
        $http({
            url: apiURL + "api/SyncUser/GetSyncUserShop",
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    };
    factory.RegisterUser = function (param, callback) {
        $http({
            url: apiURL + "api/SyncUser/RegisterUser",
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    };
    factory.GetFinalRepairOrderResult = function (param, callback) {
        $http({
            url: apiURL + "api/FinalReport/GetResult",
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    };
    factory.CheckWorkOrder = function (param, callback) {
        $http({
            url: apiURL + "api/SyncUser/CheckWorkOrder",
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    };
    factory.GetSpotRefinish = function (param, callback) {
        $http({
            url: apiURL + "api/FinalSearch/GetSpotRefinish",
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    };
    factory.CheckFleetAccount = function (param, callback) {
        $http({
            url: apiURL + "api/FleetAccount/CheckFleetAccount",
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    };
    factory.GetFinalRepairLineItem = function (param, callback) {
        $http({
            url: apiURL + "api/RepairOrderLineItem/GetLineItem",
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    };
    factory.GetFinalRepairTotals = function (param, callback) {
        $http({
            url: apiURL + "api/RepairOrderTotals/GetLineItem",
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    };
    factory.GetEstimateDisclaimer = function (param, callback) {
        $http({
            url: apiURL + "api/RepairOrderDisclaimer/GetEstimateDisclaimer",
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    };
    factory.GetExternalNotes = function (param, callback) {
        $http({
            url: apiURL + "api/RepairOrderNotes/GetExternalNotes",
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    };

    factory.GetJobType = function (param, callback) {
        $http({
            url: apiURL + "api/JobType/SetJobType",
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    };
    factory.GetShopInfo = function (param, callback) {
        $http({
            url: apiURL + "api/ShopInfo/GetShopInfo",
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    };
    factory.getTokenFromCookie = function () {
        return docCookies.getItem('token');
    }
    factory.getUserNameFromCookie = function () {
        return docCookies.getItem('userName');
    }

    factory.GetUserAndRole = function (callback) {

        $http({
            url: "Home/GetUserRole",
            method: "GET",
            param: {},
            headers: {
                'Authorization-Token': factory.getTokenFromCookie()
            }
        }).success(function (data, status, headers, config) {
            callback(data);
        }).error(function (data, status, headers, config) {
            callback(status);
        });
    };
    factory.GetUserAndRole = function (callback) {

        $http({
            url: apiURL + "api/ShopInfo",
            method: "GET",
            param: {},
            headers: {
                'Authorization-Token': factory.getTokenFromCookie()
            }
        }).success(function (data, status, headers, config) {
            callback(data);
        }).error(function (data, status, headers, config) {
            callback(status);
        });
    };

    factory.SearchFleets = function (param, callback) {
        $http({
            url: apiURL + "api/" + param.methodName,
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    };

    factory.GetFleet = function (param, callback) {
        $http({
            url: apiURL + "api/" + param.methodName,
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    }

    factory.UpdateFleet = function (param, callback) {
        $http({
            url: apiURL + "api/" + param.methodName,
            method: "POST",
            data: $.param(param),
            headers: { 'Content-Type': 'application/x-www-form-urlencoded', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    }

    factory.DeleteFleet = function (param, callback) {
        $http({
            url: apiURL + "api/" + param.methodName,
            method: "POST",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    }

    
    factory.GetLookUpValues = function (callback) {
        $http({
            url: apiURL + "api/FleetBilling/GetLookUpValues",
            method: "GET",
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    };

    factory.GetDiscountItems = function (param, callback) {
        $http({
            url: apiURL + "api/FleetBilling/GetDiscountItems",
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    }          

    factory.GetAllFleet = function (callback) {
        $http({
            url: apiURL + "api/Fleet/GetAllFleetAccounts",
            method: "GET",          
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    }

    factory.SearchLookUp = function (param, callback) {
        $http({
            url: apiURL + "api/" + param.methodName,
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    }

    factory.GetLookUp = function (param, callback) {
        $http({
            url: apiURL + "api/" + param.methodName,
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    }

    factory.UpdateLookUp = function (param, callback) {
        $http({
            url: apiURL + "api/" + param.methodName,
            method: "POST",
            data: $.param(param),
            headers: { 'Content-Type': 'application/x-www-form-urlencoded', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    }
    
    factory.GetAllLookUp = function (param, callback) {
        $http({
            url: apiURL + "api/" + param.methodName,
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    }

 factory.RegisterUserwithRole = function (param, callback) {
        $http({
            url: apiURL + "api/RoleAccess/RegisterUserwithRole",
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    };

    factory.getSyncUserwithRole = function (param, callback) {
        $http({
            url: apiURL + "api/RoleAccess/GetSyncUserwithRole",
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    };
    // 3632 Corporate.Onemaaco.com: Issues -Start
    factory.GetAllUserRole = function (callback) {
        //console.log(param);
        $http({
           
            url: apiURL + "api/RoleAccess/GetAllUserRole",
            //url: apiURL + "api/" + param.methodName,
            method: "GET",
            //params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    };
    // 3632 Corporate.Onemaaco.com: Issues -End
    factory.GetSyncVehicleYears = function (param, callback) {
        $http({
            url: apiURL + "api/" + param.methodName,
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    }

    factory.GetSyncVehicleMake = function (param, callback) {
        $http({
            url: apiURL + "api/" + param.methodName,
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    }

    factory.GetSyncVehicleModel = function (param, callback) {
        $http({
            url: apiURL + "api/" + param.methodName,
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    }

    factory.GetSyncVehicleStyle = function (param, callback) {
        $http({
            url: apiURL + "api/" + param.methodName,
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    }

    factory.GetSyncVehicleDetails = function (param, callback) {
        $http({
            url: apiURL + "api/" + param.methodName,
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    }

    factory.GetSyncVehicleDetails_Search = function (param, callback) {
        $http({
            url: apiURL + "api/" + param.methodName,
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    }

    factory.UpdateSyncVehicleDetails = function (param, callback) {
        $http({
            url: apiURL + "api/" + param.methodName,
            method: "POST",
            data: $.param(param),
            headers: { 'Content-Type': 'application/x-www-form-urlencoded', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    }

    factory.GetSyncVehicle = function (param, callback) {
        $http({
            url: apiURL + "api/" + param.methodName,
            method: "GET",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    }

    factory.DeleteSyncVehicle = function (param, callback) {
        $http({
            url: apiURL + "api/" + param.methodName,
            method: "POST",
            params: param,
            headers: { 'Content-Type': 'application/json', 'Authorization-Token': factory.getTokenFromCookie() }
        }).success(function (data, status, headers, config) {
            callback(data, status);
        }).error(function (data, status, headers, config) {
            callback(data, status);
        });
    }

    return factory;
});

//dashboard.js

MaccoApp.controller('dashboardCtrl', function ($scope, $location, MaccoAppFactory) {
     
    $scope.ShowFinalRepairOrderReport = function () {
        $location.url('/FinalReport');
    }
    $scope.IsAdmin = MaccoAppFactory.getTokenFromCookie();
    $scope.getUsername = function () {
        return docCookies.getItem('userName');

    };

    $scope.init = function () {

        $scope.CurrentUserName = $scope.getUsername();

        var params = {
            SyncUserName: $scope.CurrentUserName

        };
        MaccoAppFactory.getSyncUserwithRole(params, function (result, status) {
            if (status == 200) {
                // 3632 Corporate.Onemaaco.com: Issues -Start
                if ($scope.IsAdmin == 1 || result.UserRole == 'FleetAndReport' || result.UserRole == 'Super') {
                    // 3632 Corporate.Onemaaco.com: Issues -End
                    $("#btnfleet").show();
                }
                else
                    $("#btnfleet").hide();
                    
            }
            else {

                $("#btnfleet").hide();
            }
        });

        if (MaccoAppFactory.getTokenFromCookie()) {
            $location.url("/Dashboard");
        }
        else {
            
            MaccoAppFactory.doLogout();
        }
    };


    
});

//userand role:

MaccoApp.controller('roleAccessCtrl', function ($scope, $rootScope, $modal, filterFilter, MaccoAppFactory) {
    $scope.SyncUserInfo = [];
    $scope.SyncShopUID;
    $scope.SyncUserName;
    $scope.SyncUserUID;
    $scope.RoleName;
    $scope.Roles = [];
    $scope.init = function () {
        if (MaccoAppFactory.getTokenFromCookie()) {
            var params = {
                SyncUserName: $scope.SyncUserName
            };


            MaccoAppFactory.getSyncUser(function (result, status) {
                if (status == 200) {
                    $scope.SyncUserInfo = result;
                }
                else {
                    $scope.SyncUserInfo = null
                }
            });

            MaccoAppFactory.GetLookUpValues(function (result, status) {

                $scope.Discounts = [];
                if (status === 200) {

                    for (var i = 0; i < result.length; i++) {
                        if (result[i].LookUpType == "UserRole") {
                            $scope.Roles.push(result[i]);
                        }
                    }
                }
                else {
                    $scope.Roles = [];
                }
            });

        }
        else {
            MaccoAppFactory.doLogout();
        }
    };

    $scope.syncuserchange = function () {
        $scope.SyncUserName = $scope.item.UserName;
        $scope.SyncUserUID = $scope.item.SyncUserUID;
    };

    $scope.RegisterUser = function () {

        if ($scope.SyncUserName == 'Select' || $scope.SyncUserName == undefined) {
            $scope.successresult = '';
            $scope.result = 'Please Select the SyncUser ';
            return;
        }


        if ($scope.RoleName == 'Select' || $scope.RoleName == undefined) {
            $scope.successresult = '';
            $scope.result = 'Please Select the Role ';
            return;
        }

       
        
        var params = {
            SynUserUID: $scope.SyncUserUID,
            UserId: $scope.SyncUserName,
            role: $scope.RoleName
        };

        MaccoAppFactory.RegisterUserwithRole(params, function (result, status) {
            if (status == 200) {
                $scope.successresult = result;
                $scope.result = '';
                $scope.password = '';
                $scope.conformpassword = '';
                $scope.RoleName = '';
            }
            else {
                $scope.result = '';
                $scope.successresult = result;
            }
        });
    };
});

// user manageemt

MaccoApp.controller('RegisterCtrl', function ($scope, $http, $modal, $injector, MaccoAppFactory) {

    $scope.init = function () {
        $scope.SyncUserName = 'Select';
        MaccoAppFactory.getSyncUser(function (result, status) {
            if (status == 200) {
                $scope.SyncUserInfo = result;
            }
            else {
                $scope.SyncUserInfo = null
            }
        });
    };
    $scope.SyncUserInfo = [];
    $scope.SyncUserShopInfo = [];
    $scope.SyncShopUID;
    $scope.SyncUserName;
    $scope.syncuserchange = function () {
        $scope.SyncUserName = $scope.item.UserName;
        
        var params = {
            SynUserUID: $scope.item.SyncUserUID,
            SyncUserName: $scope.item.UserName
        };
        MaccoAppFactory.GetSyncUserShop(params, function (result, status) {
            if (status == 200) {
                $scope.SyncUserShopInfo = result;
            }
            else {
                $scope.SyncUserShopInfo = null
            }
        });
    };
    $scope.syncshopchange = function () {
        $scope.SyncShopUID = $scope.shopitem.SyncShopUID;
        $scope.username = '';
        $scope.password = '';
    };
    $scope.RegisterUser = function () {

        if ($scope.SyncUserName == 'Select' || $scope.SyncUserName == undefined) {
            $scope.successresult = '';
            $scope.result = 'Please Select the SyncUser ';
            return;
        }
        
        if ($scope.password == '' || $scope.password == undefined) {
            $scope.successresult = '';
            $scope.result = 'Please Enter the Password ';
            return;
        }
        if ($scope.conformpassword == '' || $scope.conformpassword == undefined) {
            $scope.successresult = '';
            $scope.result = 'Please Enter the Confirm Password';
            return;
        }
        if ($scope.password != $scope.conformpassword) {
            $scope.successresult = '';
            $scope.result = 'Password does not match';
            return;
        }
        $scope.SyncUserName = 'Select';
        var params = {
            SynUserUID: $scope.item.SyncUserUID,
            UserId: $scope.item.UserName,
            Password: $scope.password
        };
       
        MaccoAppFactory.RegisterUser(params, function (result, status) {
            if (status == 200) {
                $scope.successresult = result;
                $scope.result = '';
                $scope.password = '';
                $scope.conformpassword = '';
            }
            else {
                $scope.result = '';
                $scope.successresult = result;
            }
        });
    };
});