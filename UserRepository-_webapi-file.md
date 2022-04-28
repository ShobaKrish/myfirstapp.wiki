using System;
using System.Collections.Generic;
using System.Collections.Specialized;
using System.Configuration;
using System.DirectoryServices.AccountManagement;
using System.Linq;
using Macco.Model;
using System.Data.Entity;


namespace Macco.Data
{
    public class UserRepository : IUserRepository
    {
        //Temporary user set, Users must come from a database!!!!
        HashSet<User> Users = new HashSet<User>();
        AFSyncEntities context = new AFSyncEntities();
        //3632-Start
        public bool isbool;

        public SyncUserDetail GetUser(string userName, string password)
        {
            CryptoGraphy simplerAES = new CryptoGraphy();
            if (userName != null && password != null)
            {
                string Password = simplerAES.Encrypt(password);

                var myUser = (from U in context.SyncUserDetails
                              join c in context.SyncUsers on U.SyncUserUID equals c.SyncUserUID
                              join SUS in context.SyncUserShops on c.SyncUserUID equals SUS.SyncUserUID
                              join SS in context.SyncShops on SUS.SyncShopUID equals SS.SyncShopUID
                              join SSM in context.SyncShopMaps on SS.SyncShopUID equals SSM.SyncShopUID

                              where c.UserName == userName && U.Password == Password
                              select U).FirstOrDefault();


                if (myUser != null)
                {
                    SyncUserDetail user = new SyncUserDetail();
                    user.UserId = myUser.UserId;
                    user.Password = myUser.Password;
                    user.IsAdmin = myUser.IsAdmin;
                    user.UserRole = myUser.UserRole;
                    //if (myUser.IsAdmin == true)
                    //{
                    //    user.Roles.Add(new Role() { Name = "Admin" });
                    //}
                    //else
                    //{
                    //    user.Roles.Add(new Role() { Name = "Standard" });
                    //}
                    return user;
                }
                //else
                //{
                //    if (ValidateUser(userName, password))
                //    {
                //        User user = new User() { UserID = userName };
                //        user.Roles = GetRoles(userName);
                //        if (user.Roles.Count <= 0)
                //        {
                //            //All authenticated users have standard role by default if no roles were found
                //            user.Roles.Add(new Role() { Name = "Standard" });
                //        }
                //        return user;
                //    }
                //}
            }
            return null;
        }

        //public User GetUser(string userName, string password)
        //{
        //    if (userName != null && password != null)
        //    {
        //        //if (userNames.Contains(userName.ToLower()))
        //        //{
        //        //    string adminPassword = ConfigurationManager.AppSettings["adminPassword"];
        //        //    if (!string.IsNullOrEmpty(adminPassword))
        //        //    {
        //        //        Users.SingleOrDefault(u => u.UserName == "admin").Password = adminPassword;
        //        //    }
        //        //    return Users.SingleOrDefault(u => u.UserName == userName && u.Password == password);
        //        //}
        //        //else
        //        //{
        //        if (ValidateUser(userName, password))
        //        {
        //            User user = new User() { UserName = userName };
        //            user.Roles = GetRoles(userName);
        //            if (user.Roles.Count <= 0)
        //            {
        //                //All authenticated users have standard role by default if no roles were found
        //                user.Roles.Add(new Role() { Name = "Standard" });
        //            }
        //            return user;
        //        }
        //        //}
        //    }
        //    return null;
        //}

        /// <summary>
        /// Validate the user against the Active Directory
        /// </summary>
        /// <param name="userName">user name to use during validation</param>
        /// <param name="password">password of the user name </param>
        /// <returns>true if user is valid or false if not</returns>
        private bool ValidateUser(string userName, string password)
        {
            try
            {
                using (PrincipalContext pc = new PrincipalContext(ContextType.Domain, ConfigurationManager.ConnectionStrings["ADConnectionString"].ConnectionString))
                {
                    return pc.ValidateCredentials(userName, password);
                }
            }
            catch (Exception)
            {
                return false;
            }
        }

        /// <summary>
        /// Returns the roles the user is member of
        /// </summary>
        /// <param name="userName">username to search on Active Directory</param>
        /// <returns>List of roles the user is member of</returns>
        private List<Role> GetRoles(string userName)
        {
            try
            {
                List<Role> result = new List<Role>();

                using (PrincipalContext yourDomain = new PrincipalContext(ContextType.Domain, ConfigurationManager.ConnectionStrings["ADConnectionString"].ConnectionString))
                {

                    UserPrincipal user = UserPrincipal.FindByIdentity(yourDomain, userName);
                    if (user != null)
                    {
                        string validRoles = ConfigurationManager.AppSettings["userRoles"];
                        string[] appSettingsArray = new string[] { "" };
                        NameValueCollection activeDirectoryNames = new NameValueCollection();
                        if (!string.IsNullOrEmpty(validRoles))
                        {
                            appSettingsArray = validRoles.Split('|');
                            foreach (string role in appSettingsArray)
                            {
                                if (!string.IsNullOrEmpty(role))
                                {
                                    string[] values = role.Split('=');
                                    if (values.Length > 1)
                                    {
                                        if (!activeDirectoryNames.AllKeys.Contains(values[0]))
                                        {
                                            activeDirectoryNames.Add(values[0], values[1]);
                                        }
                                    }
                                }
                            }
                        }
                        PrincipalSearchResult<Principal> groups = user.GetGroups();
                        var iterGroup = groups.GetEnumerator();
                        using (iterGroup)
                        {
                            while (iterGroup.MoveNext())
                            {
                                try
                                {
                                    Principal p = iterGroup.Current;
                                    if (p is GroupPrincipal)
                                    {
                                        if (activeDirectoryNames.AllKeys.Contains(p.Name))
                                        {
                                            Role role = new Role();
                                            role.Name = activeDirectoryNames[p.Name];
                                            result.Add(role);
                                        }
                                    }
                                }
                                catch (NoMatchingPrincipalException)
                                {
                                    continue;
                                }
                            }
                        }

                    }
                }

                return result;
            }
            catch (Exception)
            {
                throw new Exception("Could not obtain list of groups the user belongs to");
            }
        }



        private List<Role> GetLookupRoles(string userName)
        {
            try
            {
                List<Role> result = new List<Role>();
                var roles = from r in context.LookUps
                            where r.LookUpType == "UserRole"
                            select r;
                return result;
            }
            catch (Exception)
            {
                throw new Exception("Could not obtain list of groups the user belongs to");
            }
        }

        public void RegisterRole(string SynUserUID, string UserId, string role)
        {


            Guid UserUID = Guid.Parse(SynUserUID);
            var query = (from Q in context.SyncUserDetails
                         where Q.SyncUserUID == UserUID && Q.UserId == UserId
                         select Q).FirstOrDefault();

            if (query != null)
            {
                query.UserRole = role;
                query.DateModified = DateTime.Now;
                context.Entry(query).State = EntityState.Modified;
                context.SaveChanges();
            }
            // 3632 Corporate.Onemaaco.com: Issues -Start
            else
            {
                throw new Exception("Could not assign Role to this User");
            }
            // 3632 Corporate.Onemaaco.com: Issues -End
        }

        public SyncUserDetail GetUserwithRole(string userName)
        {
            CryptoGraphy simplerAES = new CryptoGraphy();
            if (userName != null)
            {


                var myUser = (from U in context.SyncUserDetails
                              join c in context.SyncUsers on U.SyncUserUID equals c.SyncUserUID
                              join SUS in context.SyncUserShops on c.SyncUserUID equals SUS.SyncUserUID
                              join SS in context.SyncShops on SUS.SyncShopUID equals SS.SyncShopUID
                              join SSM in context.SyncShopMaps on SS.SyncShopUID equals SSM.SyncShopUID

                              where c.UserName == userName
                              select U).FirstOrDefault();


                if (myUser != null)
                {
                    SyncUserDetail user = new SyncUserDetail();
                    user.UserId = myUser.UserId;
                    user.Password = myUser.Password;
                    user.IsAdmin = myUser.IsAdmin;
                    user.UserRole = myUser.UserRole;

                    return user;
                }

            }
            return null;
        }
        // 3632 Corporate.Onemaaco.com: Issues -Start
        public List<SyncUser> GetAllUserRole()
        {
            List<SyncUser> SyncUserInfoList = new List<SyncUser>();


            var Result = (from W in context.SyncUsers
                         join SS in context.SyncUserShops on W.SyncUserUID equals SS.SyncUserUID
                         join SD in context.SyncUserDetails on W.SyncUserUID equals SD.SyncUserUID into leftjoinSD
                         from tbl in leftjoinSD.DefaultIfEmpty()
                             // where W.Active == true  
                         select new
                         {
                             UserRole = (tbl.UserRole != null ? tbl.UserRole : "Not Assigned"),
                             UserName = (W.UserName != null ? W.UserName : string.Empty),
                             GroupName = (W.GroupName != null ? W.GroupName : "Not Assigned"),
                             IsActive = W.Active,
                             //W.Active != false ? "Yes" : "No"
                         }).Distinct().OrderBy(x => x.UserName).ToList(); 
            //.AsEnumerable().Where(result
            //=> Convert.ToBoolean(result.IsActive != false ? "Active" : "Inactive")).ToList();
            //if (questiontext != null)
            //{
            //    query = query.Where(x => x.UserName.Contains(questiontext));
            //}
            //var Result = query.Distinct().OrderBy(x => x.UserName).ToList();
            Result.ForEach(item =>
            {
                SyncUserInfoList.Add(new SyncUser()
                {
                    UserName = item.UserName,
                    GroupName = item.GroupName,
                    UserRole = item.UserRole,
                    Active = item.IsActive
                });
                

            });
            return SyncUserInfoList;
        }

        public List<SyncUser> SearchUserRole(int currentPage, int perPageItems, string billingtype, string questiontext, string groupRoleText, string isactiveuser )
        {
            List<SyncUser> finalPagingResult = new List<SyncUser>();
            int skip = (currentPage - 1) * perPageItems;
             
           
            var query = (from W in context.SyncUsers 
                         join SS in context.SyncUserShops on W.SyncUserUID equals SS.SyncUserUID
                         join SD in context.SyncUserDetails on W.SyncUserUID equals SD.SyncUserUID into leftjoinSD
                         from tbl in leftjoinSD.DefaultIfEmpty()
                         
                         select new
                         {
                             UserRole = (tbl.UserRole != null ? tbl.UserRole : "Not Assigned"),
                             UserName = (W.UserName != null ? W.UserName : string.Empty),
                             GroupName = (W.GroupName != null ? W.GroupName : "Not Assigned"),
                             IsActive = W.Active
                          });

            if (billingtype != null)
            {
                query = query.Where(x => x.UserName.Contains(billingtype));
            }
            if (questiontext != null)
            {
                query = query.Where(x => x.UserRole.Contains(questiontext));
            }
            if (groupRoleText != null)
            {
                query = query.Where(x => x.GroupName.Contains(groupRoleText));
            }
            //if (isactiveuser ==true || isactiveuser ==false  )
            //{
            //    query = query.Where(x => x.IsActive.Equals(isactiveuser));
            //}
            if (isactiveuser == "true" || isactiveuser == "false")
            {
                
                if (isactiveuser=="true")
                {
                    isbool = true;
                }
                if (isactiveuser == "false")
                {
                    isbool = false;
                }
                query = query.Where(x => x.IsActive.Equals(isbool));
            }

            var Result = query.Distinct().OrderBy(x => x.UserName).ToList();

            foreach (var row in Result)
            {
                SyncUser fleet = new SyncUser();
                
                fleet.UserRole = row.UserRole;
                fleet.UserName = row.UserName;
                fleet.Active = row.IsActive;
                fleet.GroupName = row.GroupName;

                finalPagingResult.Add(fleet);
            }

            return finalPagingResult;
        }

        // 3632 Corporate.Onemaaco.com: Issues -End
    }


    public interface IUserRepository
        {
            SyncUserDetail GetUser(string userName, string password);
            void RegisterRole(string SynUserUID, string UserId, string role);
            SyncUserDetail GetUserwithRole(string userName);
        // 3632 Corporate.Onemaaco.com: Issues -Start
        List<SyncUser> GetAllUserRole();
        List<SyncUser> SearchUserRole(int currentPage, int perPageItems, string billingtype, string questiontext, string groupRoleText, string isactiveuser);
        // 3632 Corporate.Onemaaco.com: Issues -End

    }

}
