using System;
using System.Linq;
using System.Net;
using System.Net.Http;
using System.Web.Http;
using Macco.Service;
using Macco.Data;
using System.Web.Http.Cors;
using System.Text;
using Macco.Model;

namespace Macco.WebAPI.Controllers
{
    /// <summary>
    /// Web APIs for Managing Authorization of users
    /// </summary>
    [EnableCors(origins: "*", headers: "*", methods: "*")]
    public class RoleAccessController : BaseController
    {


         
        private IUserService _userService;

        public RoleAccessController(IUserService userService)
        {
            this._userService = userService;
        }
         [HttpGet]
        [AllowAnonymous]
        public HttpResponseMessage RegisterUserwithRole(string SynUserUID, string UserId, string role)
        {

            try
            {
                _userService.RegisterUserwithRole(SynUserUID, UserId, role);

                var resp = new HttpResponseMessage(HttpStatusCode.OK)
                {
                    Content = new StringContent("User Updated Successfully."),
                    ReasonPhrase = "User Updated Successfully."
                };
                return resp;
            }
            catch (Exception ex)
            {
                var resp = new HttpResponseMessage(HttpStatusCode.InternalServerError)
                {
                    Content = new StringContent(ex.Message),
                    ReasonPhrase = "An error occured while updating User."
                };
                return resp;
            }
        }

         [HttpGet]
         [AllowAnonymous]
         public HttpResponseMessage GetSyncUserwithRole(string SyncUserName)
         {
             var Report = _userService.GetUserwithRole(SyncUserName);
             if (Report != null)
             {
                 return Request.CreateResponse(HttpStatusCode.OK, Report);
             }
             else
             {
                 return Request.CreateResponse(HttpStatusCode.OK, "");
             }
         }
        // 3632 Corporate.Onemaaco.com: Issues -Start
        [HttpGet]
        [AllowAnonymous]
        public HttpResponseMessage GetAllUserRole()
        {
            var Report = _userService.GetAllUserRole();
            if (Report != null)
            {
                return Request.CreateResponse(HttpStatusCode.OK, Report);
            }
            else
            {
                return Request.CreateResponse(HttpStatusCode.OK, "");
            }
        }

        [HttpGet]
        [AllowAnonymous]
        public HttpResponseMessage SearchUserRole(int currentPage, int perPageItems, string billingtype, string questiontext, string groupRoleText, string isactiveuser)
        {
            var Report = _userService.SearchUserRole(currentPage, perPageItems, billingtype, questiontext, groupRoleText, isactiveuser);
            if (Report != null && Report.Count != 0)
            {
                return Request.CreateResponse(HttpStatusCode.OK, Report);
            }
            else
            {
                return Request.CreateResponse(HttpStatusCode.NoContent, "");
            }
        }
        // 3632 Corporate.Onemaaco.com: Issues -End
    }

}