## Create a partial view

* Add markup for the form with out form tags.
* Add An Action method for get type in controller.
       `[HttpGet]
        public IActionResult SubmitAjaxForm()
        {
            return View();
        }`
* Add a form markup to view with following code.
`    <form asp-action="SubmitAjaxForm" asp-controller="Home" enctype="multipart/form-data"
        data-ajax="true" 
        data-ajax-method="POST"
        data-ajax-begin="showModal"
        data-ajax-failure="onFailed"
        data-ajax-success="onSuccess"
        data-ajax-complete="onComplete"
        novalidate>

        <div id="ajaxresult">
            @await Html.PartialAsync("_submitAForm", Model)
        </div>
    </form>`