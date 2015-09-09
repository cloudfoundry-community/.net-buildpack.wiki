@model TMT.ERP.DataAccess.Model.SaleInvoice
@{
  var user = TMT.ERP.Commons.AppContext.RequestVariables.CurrentUser;
  ViewBag.Title = "Create sample order";
}
<script src="@Url.Content("~/Scripts/ERPScripts/SaleInvoices/SaleInvoice.js")"></script>
<script src="@Url.Content("~/Scripts/ERPScripts/SaleInvoices/SaleOrder.js")"></script>
<style type="text/css">
  .form-control {
    display: inline !important;
  }

  #ContactID {
    width: 25em;
  }
</style>

<script type="text/javascript">
  var roleArray = [];
  var controlInRoleArray;
  var currentUserID = $('#hdCurrentUserID').val();
  var allUOM = @Html.Raw(ViewBag.UOMByGood);

  function CalAmount(element) {
    var tr = $(element).closest('tr');
    $(".amount", tr).val(function () {
      var goodID = $("#ddlGoodID", tr).val();
      if (parseInt(goodID) > 0) {
        var qty = 0;
        if ($('.qty', tr).val() != "")
          qty = $('.qty', tr).asNumber();

        var unitprice = 0;
        if ($('.unitprice', tr).val() != "")
          unitprice = $('.unitprice', tr).asNumber();

        var disc = 0;
        if ($('.disc', tr).val() != "")
          disc = $('.disc', tr).asNumber();

        var retValue = qty * unitprice;
        if (disc > 0)
          retValue = retValue - retValue * disc / 100;
        return retValue;
      }
      else {
        return 0;
      }
    }).formatCurrency();
  }

  function CalSubTotal() {
    $(".subtotal").text(function () {
      var value = 0;
      $(".amount").each(function () {
        if ($(this).val() != "")
          value += $(this).asNumber();
      });
      return value;
    }).formatCurrency();
  }

  function CalTotal() {
    $("#txtInvoiceTotal").text(function () {
      var subtotal = 0;
      if ($('.subtotal').text() != "")
        subtotal = $('.subtotal').asNumber();
      var tax = 0;
      if ($('#txtTax').text() != "")
        tax = $('#txtTax').asNumber();

      //if ($('#chkVAT').prop('checked')) //Inclusive
      //  return subtotal;
      //else //Exclusive
      return subtotal + tax;
    }).formatCurrency();
  }

  function CalTax() {
    $("#txtTax").text(function () {
      var value = 0;
      //if ($('#chkVAT').prop('checked')) //Inclusive
      //{
      //  $("#tblSaleDetail tr").each(function () {
      //    var tr = $(this).closest('tr');
      //    var goodID = $("#ddlGoodID", tr).val();
      //    if (parseInt(goodID) > 0) {
      //      var taxvalue = $(".taxvalue", tr).asNumber();
      //      var qty = 0;
      //      if ($('.qty', tr).val() != "")
      //        qty = $('.qty', tr).asNumber();

      //      var unitprice = 0;
      //      if ($('.unitprice', tr).val() != "")
      //        unitprice = $('.unitprice', tr).asNumber();

      //      var disc = 0;
      //      if ($('.disc', tr).val() != "")
      //        disc = $('.disc', tr).asNumber();

      //      if (taxvalue > 0 & qty > 0 & unitprice > 0)
      //        value += qty * ((unitprice - (unitprice * disc / 100)) / ((100 + taxvalue) / 100)) * taxvalue / 100;
      //    }
      //    //value += taxvalue * amount / 100;
      //  });

      //}//Exclusive
      //else {
      $("#tblSaleDetail tr").each(function () {
        var tr = $(this).closest('tr');
        var goodID = $("#ddlGoodID", tr).val();
        if (parseInt(goodID) > 0) {
          var taxvalue = $(".taxvalue", tr).asNumber();
          var amount = $(".amount", tr).asNumber();

          if (taxvalue > 0 & amount > 0)
            value += taxvalue * amount / 100;
        }
      });
      //}

      if (value > 0) {
        if ($('#chkVAT').prop('checked')) //Inclusive
        {
          $('#spTotalTax').text('@Resources.Resource.Common_IncludesTax');
        }
        else {
          $('#spTotalTax').text('@Resources.Resource.Common_TotalTax');
        }
      }
      else {
        $('#spTotalTax').text('@Resources.Resource.Common_Tax');
      }
      return value;
    }).formatCurrency();
  }

  $(document).ready(function () {
    initSelectInventoryItem();
    initMultipleUOM(true);
    initFastItemPicker();
    $('#discSpan').hide();
    $('.datepicker').datepicker("setDate", 'today');
    //setControlShowHide(currentUserID, 'frm_CreateSale');

    $("#txtSupplier").autocomplete({
      source: function (request, response) {
        var term = request.term;
        $.ajax({
          type: "POST",
          url: "/Services/ContactService.asmx/GetCustomerStartWith",
          contentType: "application/json; charset=utf-8",
          dataType: "json",
          data: JSON.stringify({
            nameStartsWith: term
          }),

          success: function (data) {
            var contact = JSON.parse(data.d);
            var results = $.map(contact, function (item) {
              return { label: item.Name, value: item.ID };
            });
            response(results.slice(0, 10));
          }
        });
      },
      minLength: 0,
      focus: function (event, ui) {
        return false;
      },
      select: function (event, ui) {
        event.preventDefault();
        if (ui.item != undefined) {
          $("#txtSupplier").val(ui.item.label);
        }
      },
      change: function (event, ui) {
        event.preventDefault();
        $(this).val((ui.item ? ui.item.label : ""));
        if (!ui.item) {
          CreatePopupMessage('divMessage', '@Resources.Resource.SaleOrder_NonExistContactMessage', '@Resources.Resource.SaleOrder_NonExistContactTitle', 120, 400);
        }
      }
    }).focus();

    jQuery.validator.messages.required = "";
    $("#frmMain").validate({
      invalidHandler: function (e, validator) {
        var errors = validator.numberOfInvalids();
        if (errors) {
          var errorMiss = '@Resources.Resource.Common_ErrorMissed';
          var field = '@Resources.Resource.Common_field';
          var error = '@Resources.Resource.Common_error';
          var highligh_below = '@Resources.Resource.Common_highligh_below';
          var message = errors == 1
              ? errorMiss + ' 1 ' + field + '. ' + highligh_below
              : errorMiss + ' ' + errors + ' ' + field + 's. ' + highligh_below;
          $("div.error span").html(message);
          $("div.error").show();
        } else {
          $("div.error").hide();
        }
      },
    });


    var arrNoteID = [];

  });

  function SaveSaleInvoice(status) {
    custom.ShowBug(status);
    var qty = 1;
    var price = 1;
    var isValid = $("#frmMain").valid();
    if (!isValid) {
      return false;
    }
      
    $("#tblSaleDetail tr").each(function () {
      var tr = $(this).closest('tr');
      var goodId = $("#ddlGoodID", tr).val();
      if (goodId != undefined && goodId != "") {
        var txtQty = $(".qty", tr).asNumber();
        var ratio = $('.good-uom', tr).find('option:selected').attr('data-ratio');
        var eratio = ratio < 0 ? Math.abs(1 / ratio) : ratio;
        var sub = (ratio < 0) ? (txtQty / Math.abs(ratio)) : (txtQty * ratio);

        if (sub != parseInt(sub)) {
          var baseUnit = $('.good-uom', tr).find('option').filter(function() {
            return $(this).text().indexOf('(*)') > -1;
          }).text().replace(' (*)', '');

          $('.qty', tr).removeClass('valid error').addClass('error');

          var message = '@Html.Raw(Resources.Resource.Common_InvalidExchangeValue)'.replace('{0}', $('.good-uom', tr).find('option:selected').text()).replace('{1}', eratio).replace('{2}', baseUnit).replace('{3}', sub.toFixed(2));

            CreatePopupMessage('divMessage', message, '@Resources.Resource.Common_InvalidValue', '#');
            isValid = false;
            return false;
          } else {
            $('.qty', tr).removeClass('error'); isValid = true;
          }

          var txtPrice = $("#txtUnitPrice", tr).asNumber();
          if (txtQty == undefined || txtPrice == undefined) {
            txtQty = txtPrice = 0;
          }
          qty = qty * txtQty;
          price = price * txtPrice;
        }
      });

      if (!isValid) return false;

      if (qty <= 0 || price <= 0) {
        CreatePopupMessage('divMessage', '@Resources.Resource.Common_MessageInput', '@Resources.Resource.Common_Message', 120, 400, "#");
        return false;
      }
      //For function Note
      arrNoteID = [];
      $(".noteID").each(function () {
        if ($(this).val() != "")
          arrNoteID.push($(this).val());
      });
      //End

      var supplierName = $('#txtSupplier').val();
      var createDate = $('#txtDate').val();
      var dueDate = $('#txtDueDate').val();
      var invoiceNo = $('#txtInvoiceNo').val();
      var reference = $('#txtReference').val();
      //var stockID = $('#StockID').val();
      var currencyID = $('#CurrencyID').val();
      var vatID = $('#chkVAT').prop('checked') ? 1 : 0;
      var userID = $('#hdCurrentUserID').val();
      var supplierID = 0;
      var subTotal = $('#txtSubTotal').asNumber();
      var totalTax = $('#txtTax').asNumber();
      var totalMoney = $('#txtInvoiceTotal').asNumber();
      var saleType = 2;
      var saleInvoiceDetail = BuildJSON();


      $.ajax({
        type: "POST",
        url: "/Services/SaleInvoiceService.asmx/SaveSaleInvoice",
        async: false,
        data: JSON.stringify({
          saleInvoiceID: null,
          supplierID: supplierID,
          supplierName: supplierName,
          createDate: createDate,
          dueDate: dueDate,
          invoiceNo: invoiceNo,
          reference: reference,
          //stockID: stockID,
          currencyID: currencyID,
          vatID: vatID,
          userID: userID,
          subTotal: subTotal,
          totalTax: totalTax,
          totalMoney: totalMoney,
          status: status,
          saleType: saleType,
          saleInvoiceDetail: saleInvoiceDetail
        }),
        contentType: "application/json; charset=utf-8",
        dataType: "json",
        success: function (data) {
          var retValue = JSON.parse(data.d);
          if (retValue.indexOf("ERROR") != -1) {
            //alert(retValue);
            CreatePopupMessage('divMessage', retValue.substring(6), '@Resources.Resource.Common_Message', 120, 400, "#");
                  return;
                }
                else {
                  $("#hidNoteType").val(0);
                  $("#hidNoteFromID").val(retValue);                
                  AddNoteByNoteFromID(parseInt($("#hidNoteFromID").val()), parseInt($("#hidNoteType").val()), status);

                  if (status == 0) {
                    var msgSaveSuccess = '@Resources.Resource.Common_Msg_CreateSuccess';
                var urlSaveSuccess = '/SaleInvoice/Draft/';
                CreatePopupMessage('divMessage', msgSaveSuccess, '@Resources.Resource.Common_Message', 120, 400, urlSaveSuccess);
                  } else if (status == 1) {
                    var msgSaveSubmitSuccess = '@Resources.Resource.Common_SubmitForApproveSuccess';
                      var urlSaveSubmitSuccess = '/SaleInvoice/Awaiting/';
                      CreatePopupMessage('divMessage', msgSaveSubmitSuccess, '@Resources.Resource.Common_Message', 120, 400, urlSaveSubmitSuccess);
                      }
                      else if (status == 2) {
                        $.ajax(
                            {
                              type: 'POST',
                              url: '/SaleInvoice/CreateInvoiceStockOut',
                              traditional: true,
                              dataType: "text",
                              data: { "saleInvoiceId": retValue, "userId": userID },
                              success: function (dataStockOut) {
                                var urlSuccessStockOut = '/SaleInvoice/AwaitingDelivery/';
                                var msgSuccessStockOut = '@Resources.Resource.Common_Msg_Approved';
                                if (dataStockOut != null || dataStockOut != "") {
                                  msgSuccessStockOut += "<br/>";
                                  msgSuccessStockOut += '@Resources.Resource.Common_Msg_ShipmentNoFirstSale';
                                  msgSuccessStockOut += dataStockOut + ' ';
                                  msgSuccessStockOut += '@Resources.Resource.Common_Msg_ShipmentNoLastSale';
                                      CreatePopupMessage('divMessage', msgSuccessStockOut, '@Resources.Resource.Common_Message', 160, 400, urlSuccessStockOut);
                                } else {
                                  CreatePopupMessage('divMessage', msgSuccessStockOut, '@Resources.Resource.Common_Message', 120, 400, urlSuccessStockOut);
                                }
                            }
                          });


@*                        var msgSaveSubmitSuccess = '@Resources.Resource.Common_Msg_ApprovalSuccess';
                        var urlSaveSubmitSuccess = '/SaleInvoice/Processing/';
                        CreatePopupMessage('divMessage', msgSaveSubmitSuccess, '@Resources.Resource.Common_Message', 120, 400, urlSaveSubmitSuccess);*@
                    }
                }
              }
            });
    }

  function RemoveRow(element) {
    var rowCount = $('#tblSaleDetail tbody tr').length;
    if (rowCount < 2) {
      CreatePopupMessage('divMessage', '@Resources.Resource.Common_AtLeast1Line', '@Resources.Resource.Common_Message', 120, 400, '#');
      return;
    }
    else {
      var tr = $(element).closest('tr');
      tr.remove();
      CalSubTotal();
      CalTax();
      CalTotal();
    }
  }


@*  //LLam 3.4 check minimine price when selling
  function ChkMiniminePrice(element) {
    var unitPrice = $(element).val();
    var tbody = $(element).closest('tr');
    var miniminePrice = $("#txtMiniminePrice", tbody).val();
    var goodId = $("#ddlGoodID", tbody).val();
    if ((unitPrice != "") && (goodId != null)) {
      unitPrice = parseFloat(unitPrice.replace(",", "."));

      if (miniminePrice != "") {
        miniminePrice = parseFloat(miniminePrice);

        if (unitPrice < miniminePrice) {
          var mess = "The minimum price is " + miniminePrice + ", the unit price is less than the minimum price !";
          CreatePopupMessage('divMessage', mess, '@Resources.Resource.Common_Message_Warning', 120, 400, "#");
              //alert(mess);
            }
          }
        }
      }*@

  function AddNoteByNoteFromID(id, noteType, status) {
    var changes = "";
    if (status == 0) {
      changes = "Create";
    }
    if (status == 1) {
      changes = "Submitted";
    }
    if (status == 2) {
      changes = "Approved";
    }
    var note = {
      noteFromID: id,
      noteType: noteType,
      arrNoteID: arrNoteID,
      change: changes,
    };

    $.ajax({
      type: 'POST',
      url: '/Note/AddNoteByNoteFromID/',
      data: note,
      traditional: true,
      success: function () {
      }

    });
  }

  function BuildJSON() {
    var arrayData = [];
    $("#tblSaleDetail tr").each(function () {
      var tr = $(this).closest('tr');
      var goodID = $("#ddlGoodID", tr).val();
      var txtQty = $("#txtQty", tr).asNumber();
      var ddlTaxRateID = $("#ddlTaxRateID", tr).val();
      var ddlAccountID = $("#ddlAccountID", tr).val();
      var txtDisc = $("#txtDisc", tr).val();
      var txtDescription = $("#txtDescription", tr).val();

      //if (parseInt(goodID) > 0) {

      if (parseInt(goodID) > 0 || txtQty > 0 || parseInt(ddlTaxRateID) > 0 || parseInt(ddlAccountID) > 0 || txtDisc != "") {
        var item = {
          "goodId": goodID,
          "uomId": $('.good-uom', tr).val(),
          "quantity": $("#txtQty", tr).asNumber(),
          "ratio": $('.qty-ratio', tr).asNumber(),
          "price": $("#txtUnitPrice", tr).val(),
          "taxRateID": $("#ddlTaxRateID", tr).val(),
          "accountID": $("#ddlAccountID", tr).val(),
          "discount": $("#txtDisc", tr).val(),
          "totalMoney": $("#txtAmount", tr).val(),
          "description": $("#txtDescription", tr).val(),
        };
        arrayData.push(item);
      }
    });
    return JSON.stringify(arrayData);
  }
</script>

<input type="hidden" id="hidNoteType" value="@ViewBag.NoteType" />
<input type="hidden" id="hidNoteFromID" value="@ViewBag.NoteFromID" />
<input type="hidden" id="hdCurrentUserID" value="@user.ID" />
<input type="hidden" id="hdCurrentCompanyID" value="@user.CompanyID" />

<div class="con_content view32">
  <div class="left breadcrumbs">
    <span>@Resources.Resource.Sale_Sales</span>/
        <a href="/SaleInvoice/Dashboard/">@Resources.Resource.Sale_SaleInvoices</a>
  </div>

  <div class="con_title">
    <h1>@Resources.Resource.SaleInvoice_Create_NewSampleOrder</h1>
  </div>
  <div class="con_article left form-horizontal">
    <div class="error" style="display: none;">
      <img src="~/images/warning.gif" alt="Warning!" width="24" height="24" style="float: left; margin: 0px 10px 0px 0px;" />
      <span></span>.<br clear="all" />
    </div>
    <div id="divMessage" style="background: white;"></div>

    <div class="row" id="form_body">
      @using (Html.BeginForm(null, null, FormMethod.Post, new { id = "frmMain" }))
      {
        <div class="col-md-6">
          <div class="form-group">
            <label class="col-sm-3 control-label">@Resources.Resource.SaleInvoice_Create_InvoiceNo</label>
            <div class="col-sm-9">
              @Html.TextBox("txtInvoiceNo", (String)ViewBag.BillCode, new { @class = "form-control required" })
            </div>
          </div>
          <div class="form-group">
            <label class="col-sm-3 control-label">@Resources.Resource.SaleInvoice_Create_Reference:</label>
            <div class="col-sm-9">
              @Html.TextBox("txtReference", String.Empty, new { @class = "form-control" })
            </div>
          </div>
          <div class="form-group">
            <label class="col-sm-3 control-label">@Resources.Resource.SaleInvoice_Create_Currency:</label>
            <div class="col-sm-9">
              @Html.DropDownList("CurrencyID", (IEnumerable<SelectListItem>)ViewBag.CurrencyID, new { @class = "form-control required" })
            </div>
          </div>

          <div class="form-group" id="divvat" style="display: none">
            <label class="col-sm-3 control-label">@Resources.Resource.SaleInvoice_Create_VAT:</label>
            <div class="col-sm-9">
              @Html.CheckBox("chkVAT", false, new { @class = "checkbox" })
            </div>
          </div>
        </div>
                
        <div class="col-md-6">
          <div class="form-group">
            <label class="col-sm-3 control-label">@Resources.Resource.SaleInvoice_Create_To</label>
            <div class="col-sm-9">
              @Html.TextBox("txtSupplier", String.Empty, new { @class = "form-control required" })
            </div>
          </div>
          <div class="form-group">
            <label class="col-sm-3 control-label">@Resources.Resource.Common_Date</label>
            <div class="col-sm-9">
              @Html.TextBox("txtDate", String.Empty, new { @class = "form-control datepicker" })
            </div>
          </div>
          <div class="form-group">
            <label class="col-sm-3 control-label">@Resources.Resource.Common_DeliveryDate</label>
            <div class="col-sm-9">
              @Html.TextBox("txtDueDate", String.Empty, new { @class = "form-control datepicker" })
            </div>
          </div>
        </div>
        <table id="tblSaleDetail" cellpadding="0" cellspacing="0" width="1072">
          <thead>
            <th width="240" class="textaligncenter">@Resources.Resource.Common_ItemCode</th>
            <th width="240" class="textaligncenter">@Resources.Resource.Common_Description</th>
            <th width="85" class="paddingl20">@Resources.Resource.Common_Available</th>
            <th width="85" class="paddingl20">@Resources.Resource.SaleInvoice_QtyToBeReceived</th>
            <th width="85" class="paddingl20">@Resources.Resource.SaleInvoice_QtyToBeDelivery</th>
            <th width="80" class="paddingl20">@Resources.Resource.Common_UOM</th>
            <th width="65" align="center" class="paddingl20">@Resources.Resource.Common_Quantity</th>
            <th width="85" class="paddingl20">@Resources.Resource.SaleInvoice_Create_UnitPrice</th>
            <th width="85" class="paddingl20">@Resources.Resource.SaleInvoice_Create_Disc</th>
            <th width="260" class="textaligncenter">@Resources.Resource.Common_Account</th>
            <th width="200" class="textaligncenter">@Resources.Resource.SaleInvoice_Create_TaxRate</th>
            <th width="160" class="textaligncenter">@Resources.Resource.Common_Amount</th>
            <th width="50" align="center" class="paddingl20"></th>
          </thead>
          <tbody id="insertRow">
            @{
        var iIndexStt = 0;
            }
            @for (int iIndex = 0; iIndex < 5; iIndex++)
            {
              iIndexStt++;
              var className = (iIndexStt % 2 == 0) ? "even" : "old";
              <tr class="@className">
                <td class="paddingr5 paddingl5">
                  @*@Html.DropDownList("ddlGoodID", new SelectList(ViewBag.GoodID, "Value", "Text", ""), "", new { @class = "goodchange colCheckValid form-control" })*@
                  @Html.DropDownList("ddlGoodID", new List<SelectListItem>(), "", new { @class = "goodchange selectInvItem colCheckValid form-control" })
                </td>

                <td class="paddingr5 paddingl15">
                  <input type="text" id="txtDescription" class="form-control description" /></td>
                <td class="paddingr5 paddingl15 invItemAvailable"></td>
                <td class="paddingr5 paddingl15 invItemToBeReceived"></td>
                <td class="paddingr5 paddingl15 invItemToBeDelivered"></td>
                <td class="paddingr5 paddingl5">
                  <select class="form-control good-uom"></select><input type="hidden" class="qty-ratio" value="1" /></td>
                <td class="paddingr5 paddingl5">
                  <input type="text" id="txtQty" name="txtQty" class="allownumericwithoutdecimal text-right qty checkvalid form-control" />
                </td>
                <td class="paddingr5 paddingl5">
                  <input type="text" id="txtUnitPrice" name="txtUnitPrice" data-value="1" class="numeric unitprice currency checkvalid form-control" />
                  <input type="hidden" id="txtMiniminePrice" name="txtMiniminePrice" class="numeric miniminePrice currency checkvalid form-control" />
                </td>

                <td class="paddingr5 paddingl5">
                  <input type="text" id="txtDisc" class="numeric currency disc form-control" /></td>
                <td class="paddingr5 paddingl5">@Html.DropDownList("ddlAccountID", new SelectList(ViewBag.AccountID, "Value", "Text", ""), "", new { @class = "account checkvalid form-control" })</td>


                <td class="paddingr5 paddingl5">@Html.DropDownList("ddlTaxRateID", new SelectList(ViewBag.TaxRateID, "Value", "Text", ""), "", new { @class = "taxrate checkvalid form-control" })
                  <input type="hidden" value="0" class="taxvalue" />
                </td>
                <td class="paddingr5 paddingl5">
                  <input type="text" id="txtAmount" class="txt1 amount currency numeric form-control" readonly /></td>
                <td align="center">
                  <i class="tmt_icon tmt_table_close" id="delRow" onclick="RemoveRow(this);"></i>
                </td>
              </tr>
            }
          </tbody>
        </table>
        <div style="clear: both;"></div>
        <div class="row rowbottom margintop15 row100">
          <div class="col-md-4">
            <button class="addline btn btn-add-line" id="quick-import-inv" type="button">
              <i class="tmt_icon_large tmt_add_line left"></i>
              <span class="left">@Resources.Resource.Common_QuickImport</span>
            </button>
            <button class="addline btn btn-add-line" id="addline_CreateSale" type="button">
              <i class="tmt_icon_large tmt_add_line left"></i>
              <span class="left">@Resources.Resource.Common_AddNewLine</span>
            </button>
          </div>
          <div class="col-md-4 bold18 rowtotal">
            <p style="display: inline">
              <span class="ta_label" style="width: 70%;">@Resources.Resource.Common_SubTotal
                <span id="discSpan" style="font-style: italic; font-size: 11px;">(@Resources.Resource.Purchase_Discount_Span
                  <span id="discSpanText" style="font-style: italic; font-size: 11px;" class="currency"></span>)
                </span>
              </span>
              <span id="txtSubTotal" class="price subtotal currency textalignright" style="width: 30%">0.00</span>
            </p>

            <p>
              <span class="ta_label" style="width: 70%;" id="spTotalTax">@Resources.Resource.Common_Tax</span>
              <span class="textalignright price vat" id="txtTax" style="width: 30%">0.00</span>
            </p>

          </div>
          <div class="col-md-4 bold18">
            <p class="alert_total">
              <label class="col-sm-8 control-label">@Resources.Resource.Common_Total</label>
              <span class="col-sm-4 textalignright price total" style="background: none; color: white;" id="txtInvoiceTotal">0.00</span>
            </p>
          </div>
        </div>
      }
      <div style="clear: both;"></div>
      <div class="tmt_clr left"></div>
      <div style="clear: both;"></div>
      <div class="btn-group">
        <div class="btn-group">
          <button id="btnSaveSale" type="button" onclick="SaveSaleInvoice(0);" class="btn btn-primary">@Resources.Resource.Common_Save</button>
          <button type="button" style="margin-left: -10px;" class="btn btn-primary dropdown-toggle" data-toggle="dropdown">
            <span class="caret" style="margin-top: 0px !important;"></span>
            <span class="sr-only">Toggle Dropdown</span>
          </button>
          <ul class="dropdown-menu" role="menu">
            <li id="form_save_and_submit">
              <a href="javascript:void(0);" onclick="SaveSaleInvoice(1);">@Resources.Resource.Common_SaveAndSubmit</a>
            </li>
          </ul>
        </div>

      </div>
      <input type="button" class="btn btn-primary" id="btnSaveSubmit" onclick="SaveSaleInvoice(2);" value="@Resources.Resource.Common_Approve"/>
      <button class="btn btn-default" id="btnCancelSale">
        @Resources.Resource.Common_Cancel
      </button>
      @{Html.RenderAction("GetNotesList", "Note", new { noteType = @ViewBag.NoteType, noteFromID = @ViewBag.NoteFromID, Type = 0, dTotal = 0 });}
    </div>
  </div>
</div>

