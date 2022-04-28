// login



    <div class="container_body" ng-controller="loginCtrl" ng-intro-options="IntroOptions" ng-intro-method="CallMe" ng-init="init()">
        <form role="form" name="Index" method="post">

            <!--<img src="images/MaccoLogo.png" title="AudaExplore" class="form-signin-heading" />
            <input ng-model="userName" type="text" class="form-control" placeholder="User name" required ng-disabled="loading">
            </br>
            <input ng-model="password" type="password" class="form-control" ng-keypress="doLogin($event)" placeholder="Password" required ng-disabled="loading">

            <button class="btn btn-lg btn-primary" id="btnLogin" type="button" ng-click="doLogin($event)" style="min-width: 280px;" ng-disabled="loading">Sign in</button>

            <div class="alert alert-warning" ng-show="result" style="max-width:280px;">

                <a class="close" data-dismiss="alert" ng-click="result = undefined">×</a>
                <strong>Error! </strong>{{result}}
            </div>-->
            <div class="login_page">
                <div class="login_area">
                    <div class="login_areainner">
                        <div class="login_logo">                            
                            <img src="images/login_logo.png" alt="login logo image here" />
                        </div>

                        <div class="login_form">
                            <div class="login_congroup">
                                <input type="text" ng-model="userName" class="login_usr" placeholder="Username" />
                            </div>

                            <div class="login_congroup">
                                <input type="password" ng-model="password" class="login_pwd" placeholder="Password" ng-keypress="doLogin($event)" />
                            </div>

                            <div class="login_sub">
                                <button type="submit" class="login_sub_but" ng-click="doLogin($event)">log in</button>
                            </div>

                        </div>
                        <div class="alert alert-warning custom-alert" ng-show="result" style="max-width:280px;">

                            <a class="close" data-dismiss="alert" ng-click="result = undefined">×</a>
                            <strong>Error! </strong>{{result}}
                        </div>

                        <div class="spinnerSmallCenter" id="spinner" ng-show="loading"></div>

                    </div>

                </div>
               
            </div>
        </form>

    </div>

// role access.html



    <style>
        .reg_but1 {
            /*background: url("../images/search_bg.png") no-repeat;*/
           background:#d40e0c;
            border: medium none;
            color: #fff;
            font-family: "proxima_nova_rgbold";
            font-size: 21px;
            height: 40px;
            line-height: 14px;
            padding: 0px;
            text-align: center;
            text-transform: capitalize;
            width: 200px;
        }
         /*3632 Corporate.Onemaaco.com: Issues -Start*/

        .form-control {
            width: 215px;
            height: 30px;
        }

        .responsive-form-control {
        width:100%
        }
            .flLeft {
            float: left;
            margin-right: 8px;
            width: 125px;
        }

        .Popup .form-group {
            width: 46%;
            margin-left: 15px;
            margin-bottom: 10px;
        }

        input::-webkit-outer-spin-button,
        input::-webkit-inner-spin-button {
            -webkit-appearance: none;
        }

        input[type="number"] {
            -moz-appearance: textfield;
        }

        .del-modal-window .modal-dialog .modal-content {
            width: 475px !important;
        }

        .form-textArea-control {
            width: 581px;
            height: 42px;
            background-color: #fff;
            border: 1px solid #ccc;
            border-radius: 4px;
            resize: none;
        }

        .textArea {
            height: 42px !important;
        }

        .edit-modal-window .modal-dialog .modal-content, .edit-modal-window .modal-dialog {
            width: 800px !important;
        }


        /*3632 Corporate.Onemaaco.com: Issues -End*/
    </style>


    <div class="container_body" ng-controller="roleAccessCtrl" ng-intro-options="IntroOptions" ng-intro-method="CallMe" ng-init="init()">
        <div viewer-menu></div>
        <br />
        <div class="container-fluid">
            <!--<div class="wrapper">
                <!--Assign role start here-->
                <div class="searcharea clearfix">
                    <h2>Assign User Role</h2>

                    <div class="search_in col-lg-2 col-md-2 padl0">
                        <div class="form-group">
                            <label class="lbl-txt"> Sync User</label>
                            <div class="control-group">
                                <select ng-options="size as size.UserName for size in SyncUserInfo"
                                        ng-model="item" ng-change="syncuserchange()" ng-init="Select = Select || options[0].value">
                                    <option value="">Select</option>
                                </select>
                            </div>
                        </div>

                    </div>
                    <div class="search_in col-lg-2 col-md-2 padl0">
                        <div class="form-group">
                            <label class="lbl-txt">User Role </label>
                            <div class="control-group">
                                <select ng-model="RoleName">
                                    <option value="">Please Select</option>
                                    <option data-ng-repeat="d in Roles" value="{{d.LookUpValue}}" ng-selected="RoleName==d.LookUpValue">{{d.LookUpValue}}</option>
                                </select>
                            </div>

                        </div>

                    </div>

                    <!--<div style="float:none;">-->
                    <div class="action_item col-lg-2 col-md-6">
                        <button type="submit" class="reg_but1" ng-click="RegisterUser()">Assign Role</button>
                    </div>
                    <!--</div>-->
                    <!--3632 Corporate.Onemaaco.com: Issues -Start-->
                    <div class="search_in col-lg-2 col-md-2 padl0">
                        <div class="form-group">
                            <div class="alert alert-warning custom-alert custom-alert-reg" ng-hide="!result" ng-show="result" style="max-width:150px;">

                                <a class="close" data-dismiss="alert" ng-click="result = undefined">×</a>
                                <strong>Error! </strong>{{result}}
                            </div>
                            <div ng-show="successresult" ng-hide="!successresult" style="max-width:350px;" class="msg-suc">

                                <a class="close" data-dismiss="alert" ng-click="result = undefined">×</a>
                                <strong style="color:green"> {{successresult}}</strong>
                            </div>
                        </div>
                    </div>


                </div>

                <!--Assign role ends here-->
            <!--Search,Grid,pagination -starts here-->
                
                        <div class="searcharea ">

                            <h2>List of Users</h2>
                            <!--Search Filter for grid-->
                            <div class="searcharea clearfix">


                                <div class="search_in col-lg-2 col-md-2 padl0">
                                    <div class="form-group">
                                        <label class="lbl-txt">Sync User </label>
                                        <input type="text" placeholder="" ng-model="syncUserText" id="syncUserText" class="shop_na" />

                                    </div>
                                </div>
                                <div class="search_in col-lg-2 col-md-2 padl0">
                                    <div class="form-group ">
                                        <label class="lbl-txt">User Role</label>

                                        <select class="form-control txtType responsive-form-control" ng-model="userRoleText">
                                            <option value="">Please Select</option>
                                            <option ng-repeat="item in SyncdistinctUserRole" ng-value="item.UserRole">{{item.UserRole}}</option>
                                        </select>

                                    </div>
                                </div>

                                <div class="search_in col-lg-2 col-md-2 padl0  ">
                                    <div class="form-group ">
                                        <label class="lbl-txt">Group Role</label>

                                        <select class="form-control txtType responsive-form-control" ng-model="groupRoleText">
                                            <option value="">Please Select</option>
                                            <option ng-repeat="item in SyncdistinctGroupName  " ng-value="item.GroupName">{{item.GroupName}}</option>
                                        </select>
                                    </div>
                                </div>
                                <div class="search_in col-lg-2 col-md-2 padl0">
                                    <div class="form-group ">
                                        <label class="lbl-txt">IsActiveUser</label>
                                        <select class="form-control txttype responsive-form-control" ng-model='form.type' required ng-options='option.Active for option in SyncdistinctActive '></select>

                                    </div>
                                </div>

                                <div class="action_item col-lg-3 col-md-3  padl0">
                                    <button class="search_inner" type="submit" ng-click="SearchUserRole()">Search</button>
                                </div>



                            </div>
                            <!-- Search Filter for grid-->
                            <!-- grid starts here-->
                            <div class="gridtable" ng-show="filteredItems > 0">
                                <div>
                                    <table id="myTable" class="order_table clear" style="width:100%">
                                        <thead>
                                            <tr>
                                                <!--<th style="white-space:nowrap;">
                                            S.No.
                                        </th>-->
                                                <th style="white-space:nowrap;table-layout:auto; width:100px">
                                                    <a href="" ng-click="sortType = 'UserName'; sortReverse = !sortReverse">
                                                        Sync User
                                                        <span ng-show="sortType == 'UserName' && !sortReverse" class="fa fa-caret-down"></span>
                                                        <span ng-show="sortType == 'UserName' && sortReverse" class="fa fa-caret-up"></span>
                                                    </a>
                                                </th>
                                                <th style="white-space:nowrap;table-layout:auto; width:100px">
                                                    <a href="" ng-click="sortType = 'UserRole'; sortReverse = !sortReverse">
                                                        User Role
                                                        <span ng-show="sortType == 'UserRole' && !sortReverse" class="fa fa-caret-down"></span>
                                                        <span ng-show="sortType == 'UserRole' && sortReverse" class="fa fa-caret-up"></span>

                                                    </a>
                                                </th>
                                                <th style="white-space:nowrap;table-layout:auto; width:100px">
                                                    <a href="" ng-click="sortType = 'GroupName'; sortReverse = !sortReverse">
                                                        Group Role
                                                        <span ng-show="sortType == 'GroupName' && !sortReverse" class="fa fa-caret-down"></span>
                                                        <span ng-show="sortType == 'GroupName' && sortReverse" class="fa fa-caret-up"></span>
                                                    </a>
                                                </th>
                                                <th style="white-space:nowrap; table-layout:auto; width:100px ">
                                                    <a href="" ng-click="sortType = 'Active'; sortReverse = !sortReverse">
                                                        IsActiveUser?
                                                        <span ng-show="sortType == 'Active' && !sortReverse" class="fa fa-caret-down"></span>
                                                        <span ng-show="sortType == 'Active' && sortReverse" class="fa fa-caret-up"></span>
                                                    </a>
                                                </th>

                                            </tr>
                                        </thead>
                                        <tbody>
                                            <tr ng-repeat="item in SyncUserRole| orderBy:sortType:sortReverse  | Pagestart:(currentPage-1)*PerPageItems | limitTo:PerPageItems ">
                                                <!--<td>1</td>-->
                                                <td style="text-align: center; vertical-align: middle;">{{item.UserName}}</td>
                                                <td style="text-align: center; vertical-align: middle;">{{item.UserRole}}</td>
                                                <td style="text-align: center; vertical-align: middle;">{{item.GroupName}}</td>
                                                <td style="text-align: center; vertical-align: middle;">{{item.Active}}</td>
                                                <!-- <td>1</td><td>Roy</td><td>Admin</td>-->
                                            </tr>
                                        </tbody>

                                    </table>
                                </div>
                            </div>

                            <!-- grid ends here-->
                            <!--pagination-->

                            <div class="order_results" ng-show="filteredItems > 10">
                                <div class="res_page" ng-show="filteredItems > 0">
                                    <pagination boundary-links="true" page="currentPage" total-items="filteredItems" items-per-page="PerPageItems" max-size="5" previous-text="Previous" next-text="Next" first-text="First" last-text="Last" ng-model="currentPage" rotate="false" num-pages="numPages"></pagination>
                                </div>
                                <div class="rec_pan" ng-show="filteredItems > 0">
                                    <label for="PerPageItems" style="font-weight:normal;">Items Per Page</label> <select ng-model="PerPageItems">
                                        <option value="10">10</option>
                                        <option value="15">15</option>
                                        <option value="20">20</option>
                                        <option value="50">50</option>
                                        <option value="100">100</option>
                                    </select>
                                </div>
                            </div>

                            <!--pagination-->
                            <!--3632 Corporate.Onemaaco.com: Issues -End-->
                        </div>

            <!--Search,Grid,pagination -ends here-->
                         
                     </div>
                </div>
 

 // menu .html

<nav ng-controller="loginCtrl">
    <div class="headerarea">
        <div class="logoarea">
            <a href="#/Dashboard"><img src="images/logo.png" alt="logo image here" /></a>
        </div>
        <div class="mainmenu">
            <div class="nav navbar-nav">
                <div class="menuarea_1">
                    <ul class="mainmenu_ul">
                        <li class="menufirst">
                             <!--3632 Corporate.Onemaaco.com: Issues -Start-->
                            <!--<a href="#/tableau" ng-click="ShowTableau()" class="dropdown-toggle dropfirst" data-toggle="dropdown">Tableau</a>-->                           
                          <a href="https://visualinsight.audaexplore.com/auth?destination=%2F" target="_blank">Tableau</a>
                            <!--3632 Corporate.Onemaaco.com: Issues -End-->
                         </li>
                       
                        <li class="menusecond dropdown">
                            <a href="#" class="dropdown-toggle" data-toggle="dropdown" ng-hide="HideMenu('User Management')" ng-show="ShowMenu('User Management')"> User Management<img class="down_icon" src="images/dd_icon.png"></a>
                            <ul class="submenu dropdown-menu" role="menu">
                                <li><a href="#/Register" id="menuRegister" ng-hide="HideMenu('User Management')" ng-show="ShowMenu('User Management')">Reset Password</a></li>
                                <li><a href="#/Role" id="menuRole" ng-hide="HideMenu('User Management')"   ng-show="ShowMenu('User Management')">Assign Role</a></li>
                               
                            </ul>
                        </li>

                        <li class="menuthird dropdown">
                            <a href="#" class="dropdown-toggle" data-toggle="dropdown">Reports<img class="down_icon" src="images/dd_icon.png"></a>
                            <ul class="submenu dropdown-menu" role="menu">
                                <li><a href="#/FinalReport" id="menuRegister">Final Invoice</a></li>
                            </ul>
                        </li>                        

                        <li class="menuthird dropdown">
                            <a href="#" class="dropdown-toggle" data-toggle="dropdown" ng-hide="HideMenu('Fleet')" ng-show="ShowMenu('Fleet')">Fleet<img class="down_icon" src="images/dd_icon.png"></a>
                            <ul class="submenu dropdown-menu" role="menu">
                                <li><a href="#/FleetAccount" id=" menuregister" ng-hide="HideMenu('Fleet')" ng-show="ShowMenu('Fleet')">Account</a></li>
                                <li><a href="#/FleetBilling" id=" menuregister" ng-hide="HideMenu('Fleet')" ng-show="ShowMenu('Fleet')">Discount</a></li>                                
                                <li><a href="#/FleetRequiredFields" id=" menuregister" ng-hide="HideMenu('Fleet')" ng-show="ShowMenu('Fleet')">Required Fields</a></li>
                                <li><a href="#/FleetRequiredQuestions" id=" menuregister" ng-hide="HideMenu('Fleet')" ng-show="ShowMenu('Fleet')">Required  Questions</a></li>
                                <li><a href="#/FleetRequiredForms" id=" menuregister" ng-hide="HideMenu('Fleet')" ng-show="ShowMenu('Fleet')">Required Forms</a></li>
                                <li><a href="#/FleetRequiredDocuments" id=" menuregister" ng-hide="HideMenu('Fleet')" ng-show="ShowMenu('Fleet')">Required  Documents</a></li>
                                <!--<li><a href="#" id=" menuregister">Config</a></li>-->                                
                            </ul>
                        </li>

                       

                        <li class="menuthird">
                            <a href="#/FleetCoupon" id=" menuregister" ng-hide="HideMenu('Fleet')" ng-show="ShowMenu('Fleet')">Coupon</a>
                        </li>
                        <!--3632 Corporate.Onemaaco.com: Issues -Start-->
                        <li class="menuthird">
                            <a href="#/SyncVehicle" id=" menuregister" ng-hide="HideMenu('Vehicle')" ng-show="ShowMenu('Vehicle')">Vehicle</a>
                        </li>
                        <!--3632 Corporate.Onemaaco.com: Issues -End-->
                        <li class="menuthird dropdown">
                            <a href="#" class="dropdown-toggle" data-toggle="dropdown" ng-hide="HideMenu('Settings')" ng-show="ShowMenu('Settings')" >Settings<img class="down_icon" src="images/dd_icon.png"></a>
                            <ul class="submenu dropdown-menu" role="menu">
                                <li><a href="#/LookUp" id="menuRegister" ng-hide="HideMenu('Settings')" ng-show="ShowMenu('Settings')">LookUp</a></li>
                                <!--<li><a href="#/FleetConfig" id="menuRegister" ng-hide="HideMenu('Settings')" ng-show="ShowMenu('Settings')">Config</a></li>-->
                            </ul>
                        </li>


                        <li class="logout_menu dropdown pull-right" style="padding:10px 10px;border:none;">
                            <a href="#" style="border:none;"  class="dropdown-toggle" data-toggle="dropdown"><img class="down_icon down_icon_usr" src="images/profile_icon.png"> <span class="user_icon">Welcome {{getUsername()}}<img class="down_icon" src="images/dd_icon.png"></span></a>

                            <ul class="logoutarea dropdown-menu" role="menu">
                                <li><a href="#/login" ng-click="doLogout()">log out</a></li>
                            </ul>

                        </li>


                    </ul>
                </div>
            </div>
        </div>



        <script type="text/javascript" language="javascript">
            $(document).ready(function () {

                //$(".submenu").css("display", "none");

                //$(".menufirst a").click(function () {

                //    $(".menufirst .submenu").toggle();
                //    $(".menusecond .submenu").css("display", "none");
                //    $(".menuthird .submenu").css("display", "none");
                //});

                //$(".menusecond a").click(function () {
                //    $(".menusecond .submenu").toggle();
                //    $(".menufirst .submenu").css("display", "none");
                //    $(".menuthird .submenu").css("display", "none");
                //});


                //$(".menuthird a").click(function () {
                //    $(".menuthird .submenu").toggle();
                //    $(".menufirst .submenu").css("display", "none");
                //    $(".menusecond .submenu").css("display", "none");
                //});



                //$(".logoutarea").css("display", "none");
                //$(".logout_menu").click(function () {
                //    $(".logoutarea").toggle();
                //    (".menufirst .submenu").css("display", "none");
                //    $(".menusecond .submenu").css("display", "none");
                //    $(".menuthird .submenu").css("display", "none");
                //});

                $(".search_in:last-child").css("margin", "0 0 0 0");
            });

        </script>
    </div>
</nav>

//dashboard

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
