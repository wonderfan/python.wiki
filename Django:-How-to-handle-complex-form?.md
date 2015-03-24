### The template codes:

```
{% extends 'base.html' %}
{% load i18n %}
{% block title %}{% trans "Firewall Details" %}{% endblock %}

{% block css %}
  {% include "project/gateway_firewalls/style.html" %}
{% endblock %}

{% block page_header %}
{% include "horizon/common/_page_header.html" with title=_("Firewall Details") %}
{% endblock page_header %}

{% block main %}
<style type="text/css" charset="utf-8">
    .form-row-label{
        font-size:85%;
        padding:5px;
        margin-bottom:2px;
    }
    .form-row{
        min-height:85px;
    }
</style>
<form id="firewall-detail" class="firewall-detail">
    <div class="row-fluid">
        <div class="col-md-3"><label class="well well-sm form-row-label">Name:</label></div>
        <div class="col-md-6"><input type="text" class="col-md-5" name="firewall_name" value="{{ firewall_name}}" /></div>
        <div class="col-md-3"><button class="btn btn-primary pull-right" id="firewall-submit" type="submit">Submit</button></div>
    </div>
    <div class="row-fluid form-row">
        <div class="col-md-3"><label class="well well-sm form-row-label">Comments:</label></div>
        <div class="col-md-6">
            <textarea type="textarea" class="col-md-5" name="firewall_desc" >{{ firewall_desc}}</textarea>         
        </div>
        <div class="col-md-3">
            <input type="hidden" id="mode" name="mode" value="{{mode}}" />
            <input type="hidden" id="ci_index" name="ci_index" value="{{CI_index}}" />
            {% csrf_token %}
        </div>
    </div>
    <div class="panel-group" id="firewall-accordion">
        <h3>Guest VM Inbound Traffic</h3>
        {% for name,items in firewallDetail.incoming.items %}
        <div class="panel panel-default">
            <div class="panel-heading">
                <a class="panel-title" data-toggle="collapse" data-parent="#firewall-accordion" href="#collapse-in{{forloop.counter}}"> {{items.verbose_name}}</a>
            </div>
            <div id="collapse-in{{forloop.counter}}" class="panel-collapse collapse">
                <div class="panel-body">       
                    <div class="table_wrapper">
                       <table id="{{name}}" class="table table-bordered table-striped datatable">
                        <thead>  
                          <tr class="table_caption">
                            <th class="table_header" colspan="12">                            
                                <div class="table_actions clearfix">               
                                    <a href="#" title="Add new rule" class="btn btn-default btn-sm btn-create add-rule-action" id="{{name}}__action_addrule">Add new rule</a>   
                                </div>
                            </th>
                          </tr>
                          <tr> 
                              <th class="sortable normal_column">Protocol</th>        
                              <th class="sortable normal_column">Source</th>        
                              <th class="sortable normal_column">Source Port</th>        
                              <th class="sortable normal_column">Destination</th>        
                              <th class="sortable normal_column">Destination Port</th>        
                              <th class="sortable hide normal_column">Action</th>        
                              <th class="sortable normal_column">Log</th>        
                              <th class="sortable hide normal_column">State New</th>        
                              <th class="sortable hide normal_column">State Invalid</th>        
                              <th class="sortable hide normal_column">State Established</th>        
                              <th class="sortable hide normal_column">State Related</th>        
                              <th class="actions_column">Actions</th>        
                          </tr>
                        </thead>  
                        <tbody>
                            {% if items.rule|length > 0%}
                                {% for item in items.rule %}
                                <tr data-object-id="{{forloop.counter}}" >                              
                                    <td class="sortable normal_column">{{item.protocol}}</td>       
                                    <td class="sortable normal_column">{{item.source_network}}</td>
                                    <td class="sortable normal_column">{{item.source_port}}</td>
                                    <td class="sortable normal_column">{{item.destination_network}}</td>
                                    <td class="sortable normal_column">{{item.destination_port}}</td>
                                    <td class="hide sortable normal_column">{{item.action}}</td>
                                    <td class="sortable normal_column">{{item.log}}</td>
                                    <td class="hide sortable normal_column">{{item.state_new}}</td>
                                    <td class="hide sortable normal_column">{{item.state_invalid}}</td>
                                    <td class="hide sortable normal_column">{{item.state_established}}</td>
                                    <td class="hide sortable normal_column">{{item.state_related}}</td>     
                                    <td class="actions_column">
                                        <button class="btn btn-default row-edit"><span class="glyphicon glyphicon-edit"></span></button>
                                        <button class="btn btn-default raise-priority"><span class="glyphicon glyphicon-circle-arrow-up"></span></button>
                                        <button class="btn btn-default lower-priority"><span class="glyphicon glyphicon-circle-arrow-down"></span></button>
                                        <button class="btn btn-default delete-rule"><span class="glyphicon glyphicon-remove-sign"></span></button>
                                    </td>
                                </tr>
                                {% endfor %}
                            {% else %}                                  
                                <tr class="odd empty">                       
                                  <td colspan="12">No items</td>
                                </tr>
                            {% endif %}
                        </tbody> 
                        <tfoot>      
                          <tr>
                            <td colspan="12">
                              <span class="table_count"></span>          
                            </td>
                          </tr>
                        </tfoot>   
                      </table>
                    </div>
                </div>
            </div>
        </div>
        {% endfor %}
        
        <h3>Guest VM Outbound Traffic</h3>
        {% for name,items in firewallDetail.outcoming.items %}
        <div class="panel panel-default">
            <div class="panel-heading">
                <a class="panel-title" data-toggle="collapse" data-parent="#firewall-accordion" href="#collapse-out{{forloop.counter}}"> {{items.verbose_name}}</a>
            </div>
            <div id="collapse-out{{forloop.counter}}" class="panel-collapse collapse">
                <div class="panel-body">       
                    <div class="table_wrapper">
                       <table id="{{name}}" class="table table-bordered table-striped datatable">
                        <thead>  
                          <tr class="table_caption">
                            <th class="table_header" colspan="12">                            
                                <div class="table_actions clearfix">               
                                    <a href="#" title="Add new rule" class="btn btn-default btn-sm btn-create add-rule-action" id="{{name}}__action_addrule">Add new rule</a>   
                                </div>
                            </th>
                          </tr>
                          <tr> 
                              <th class="sortable normal_column">Protocol</th>        
                              <th class="sortable normal_column">Source</th>        
                              <th class="sortable normal_column">Source Port</th>        
                              <th class="sortable normal_column">Destination</th>        
                              <th class="sortable normal_column">Destination Port</th>        
                              <th class="sortable hide normal_column">Action</th>        
                              <th class="sortable normal_column">Log</th>        
                              <th class="sortable hide normal_column">State New</th>        
                              <th class="sortable hide normal_column">State Invalid</th>        
                              <th class="sortable hide normal_column">State Established</th>        
                              <th class="sortable hide normal_column">State Related</th>        
                              <th class="actions_column">Actions</th>        
                          </tr>
                        </thead>  
                        <tbody>
                            {% if items.rule|length > 0%}
                                {% for item in items.rule %}
                                <tr data-object-id="{{forloop.counter}}" >                              
                                    <td class="sortable normal_column">{{item.protocol}}</td>       
                                    <td class="sortable normal_column">{{item.source_network}}</td>
                                    <td class="sortable normal_column">{{item.source_port}}</td>
                                    <td class="sortable normal_column">{{item.destination_network}}</td>
                                    <td class="sortable normal_column">{{item.destination_port}}</td>
                                    <td class="hide sortable normal_column">{{item.action}}</td>
                                    <td class="sortable normal_column">{{item.log}}</td>
                                    <td class="hide sortable normal_column">{{item.state_new}}</td>
                                    <td class="hide sortable normal_column">{{item.state_invalid}}</td>
                                    <td class="hide sortable normal_column">{{item.state_established}}</td>
                                    <td class="hide sortable normal_column">{{item.state_related}}</td>     
                                    <td class="actions_column">
                                        <button class="btn btn-default row-edit"><span class="glyphicon glyphicon-edit"></span></button>
                                        <button class="btn btn-default raise-priority"><span class="glyphicon glyphicon-circle-arrow-up"></span></button>
                                        <button class="btn btn-default lower-priority"><span class="glyphicon glyphicon-circle-arrow-down"></span></button>
                                        <button class="btn btn-default delete-rule"><span class="glyphicon glyphicon-remove-sign"></span></button>
                                    </td>
                                </tr>
                                {% endfor %}
                            {% else %}                                  
                                <tr class="odd empty">                       
                                  <td colspan="12">No items</td>
                                </tr>
                            {% endif %}
                        </tbody> 
                        <tfoot>      
                          <tr>
                            <td colspan="12">
                              <span class="table_count"></span>          
                            </td>
                          </tr>
                        </tfoot>   
                      </table>
                    </div>
                </div>
            </div>
        </div>
        {% endfor %}

    </div>
</form>

{% endblock %}

{% block footer %}
<script type='text/javascript' charset='utf-8'>
 
    function getTableData(table_id){
        var data = [];
        $("#"+table_id).find("tbody").find("tr").each(function(idx,el){
            var row = get_data_from_table_row(el);
            data.push(row);     
        });
        return data;
    }
    
    function get_data_from_table_row(el){
        var row = {};
        var tr = $(el);
        var id = tr.attr("data-object-id");     
        row.id = id;
        tr.find("td").each(function(idx,el){            
                switch(idx){
                    case 0:
                        row.protocol = $(el).text();
                        break;
                    case 1:
                        row.source_network = $(el).text();
                        break;
                    case 2:
                        row.source_port = $(el).text();
                        break;                  
                    case 3:
                        row.destination_network = $(el).text();
                        break;
                    case 4:
                        row.destination_port = $(el).text();
                        break;  
                    case 5:
                        row.action = $(el).text();
                        break;
                    case 6:
                        row.log = $(el).text();
                        break;
                    case 7:
                        row.state_new = $(el).text();
                        break;
                    case 8:
                        row.state_invalid = $(el).text();
                        break;                                                                                          
                    case 9:
                        row.state_established = $(el).text();
                        break;
                    case 10:
                        row.state_related = $(el).text();
                        break;
                    case 11:
                        break;
                    default:
                        break;                      
                };              
        });
        
        return row;
    }
    var network_groups = ["vm_sl_public_subnet","vm_openvpn_subnet","vm_customer_subnet","vm_sl_private_subnet"];   
    $(document).ready(function(){
        horizon = horizon || {};
        horizon.gateway_firewall_detail = {};
        $("#firewall-submit").click(function(e){
            e.preventDefault();
            $("div[id^=collapse]").addClass("collapse in");
            var data = {};
            data.name = $("input[name=firewall_name]").val();
            data.description = $("textarea[name=firewall_desc]").val();
            var get_data = function(table_id){
                var temp = [];
                var number = 1000;
                $("#"+table_id).find("tbody").find("tr").each(function(idx,el){
                    var row = {};
                    var tr = $(el); 
                    row.number = number++;                  
                    tr.find("td").each(function(idx,el){    
                            switch(idx){
                                case 0:
                                    var protocol = $(el).text();
                                    if($.trim(protocol) != ""){
                                        row.protocol = protocol;
                                    }                                    
                                    break;
                                case 1:
                                    var source = $(el).text();
                                    source = $.trim(source);
                                    if( source != ""){
                                        row.source = {};
                                        if($.inArray(source,network_groups) == -1){
                                            row.source.address = source;
                                        }else{
                                            row.source.group = {"network-group":source};
                                        }
                                    }                                   
                                    break;
                                case 2:
                                    var port = $(el).text();
                                    if($.trim(port) != ""){
                                        if(row.source){
                                            row.source.port = port;
                                        }
                                    }
                                    break;
                                case 3:
                                    var destination = $(el).text();
                                    destination = $.trim(destination);
                                    if( destination != ""){
                                        row.destination = {};
                                        if($.inArray(destination,network_groups) == -1){
                                            row.destination.address = destination;
                                        }else{
                                            row.destination.group = {"network-group":destination};
                                        }
                                    }                                   
                                    break;  
                                case 4:
                                    var port = $(el).text();
                                    if($.trim(port) != ""){
                                        if(row.destination){
                                            row.destination.port = port;
                                        }
                                    }
                                    break;
                                case 5:
                                    row.action = $(el).text();
                                    break;
                                case 6:
                                    var log = $(el).text();
                                    if($.trim(log) != ""){
                                        row.log = log;
                                    }
                                    break; 
                                case 7:
                                    var state_new = $(el).text();                                    
                                    if($.trim(state_new) != ""){
                                        if(!row.state){
                                            row.state = {};
                                        }
                                        row.state["new"] =state_new;
                                    }                                   
                                    break;
                                case 8:
                                    var state_invalid = $(el).text();
                                    if($.trim(state_invalid) != ""){
                                        if(!row.state){
                                            row.state = {};
                                        }                                        
                                        row.state["invalid"] =state_invalid;
                                    }   
                                    break;                                                                                                                                                                                      
                                case 9:
                                    var established = $(el).text();  
                                    if($.trim(established) != ""){
                                        if(!row.state){
                                            row.state = {};
                                        }                                        
                                        row.state["established"] =established;
                                    } 
                                    break;
                                case 10:
                                    var related = $(el).text();
                                    if($.trim(related) != ""){
                                        if(!row.state){
                                            row.state = {};
                                        }                                        
                                        row.state["related"] =related;
                                    }       
                                    break;
                                case 11:
                                    break;
                                default:
                                    break;                      
                            };              
                    });
                    
                    if(row.action){
                        temp.push(row);
                    }   
                        
                });
                return temp;
            };
            data.firewallDetail = {};
            data.firewallDetail.id = "CI"+$("#ci_index").val()+"_customized_cgw_firewall";
            var tables = $("table").map(function(idx,el){return $(el).attr("id");});
            $.each(tables,function(idx,el){
                var rule = get_data(el);
                if(!$.isEmptyObject(rule)){
                    data.firewallDetail[el] = {"rule":rule};
                }
            });
            console.log(JSON.stringify(data));
            $.ajax({
                url:location.href,
                type:"POST",
                data: {"firewall":JSON.stringify(data)},
                beforeSend:function(xhr){
                    xhr.setRequestHeader("X-CSRFToken", $("input[name=csrfmiddlewaretoken]").val());
                },
                success:function(reply,status,xhr){
                    var msg = Hogan.compile($("#alert_message_template").html());
                    $(".messages").append(msg.render({type:"success",message:reply}));
                    $(".messages").append(msg.render({type:"success",message:"Redirect to Firewall List page"}));
                    setTimeout( function(){ window.location.href = "/project/gateway_firewalls/"; }, 3000);
                },
                error:function(reply,status,xhr){
                    var msg = Hogan.compile($("#alert_message_template").html());
                    $(".messages").append(msg.render({type:"error",message:reply}));
                }
            });

            $("div[id^=collapse]").removeClass("in");           
        });
        bind_click_event_to_row_buttons();
    });
       
</script>

<script type="text/javascript" charset='utf-8'>
    
    function bind_click_event_to_row_buttons(options) {
        var suffix = "";
        if(typeof options != "undefined" && options.new_row == true) {
            suffix = "-new";
        }
        if(suffix) {
            $(".raise-priority").addClass("raise-priority"+suffix);
            $(".lower-priority").addClass("lower-priority"+suffix);
            $(".delete-rule").addClass("delete-rule"+suffix);
        }
        $(".raise-priority"+suffix).click(function(e){
            e.preventDefault();
            $(this).parents('tr').insertBefore($(this).parents('tr').prev());
        });

        $(".lower-priority"+suffix).click(function(e){
            e.preventDefault();
            $(this).parents('tr').insertAfter($(this).parents('tr').next());
        });
        
        $(".delete-rule"+suffix).click(function(e){
            e.preventDefault();
            $(this).parents('tr').remove();
        }); 
    }
    
    function get_data_from_modal(){
        var record = {};
        $("#table_modal_wrapper :input").each(function(idx,el){
            var el = $(el);
            record[el.attr("name")]= el.val();
        });
        return record;
    }
    
    function init_table_add_rule_action(table_id){
        var add_rule_action_id = "#"+table_id+"__action_addrule";
        $(add_rule_action_id).off("click");
        $(add_rule_action_id).click(function(e){
            e.stopPropagation();
            e.preventDefault();
            var tmpl_id = "#template-rule";
            var tmpl = Hogan.compile($(tmpl_id).html());
            var modal_data = {modal_id:"add-rule-modal",title:"Add New Rule",save:"Add", close:"Close",btn_id:"add-rule"};
            var row_data = {"protocol":"","source_network":"","source_port":"","destination_network":"","destination_port":"","action":"","log":"","state_new":"","state_invalid":"","state_established":"","state_related":""};
            var el = tmpl.render($.extend(modal_data,row_data));
            $("#table_modal_wrapper").empty();
            $(el).appendTo("#table_modal_wrapper");
            $("#add-rule-modal").modal("show");
            $("#add-rule").click(function(e){
                e.stopPropagation();
                e.preventDefault();
                var record = get_data_from_modal();
                if(validator.do_validation(record)){                
                    var mode = $("#mode").val();
                    var tr_selector_in_table = "#"+table_id+" tbody tr";
                    if(mode=="create" || mode == "update"){
                        var tr_length = $(tr_selector_in_table).length;
                        var td_length = $("#"+table_id+" tbody tr td").length;
                        if(tr_length==1 && td_length==1){
                            $(tr_selector_in_table).remove();
                        }               
                    }
                    var row_id = $(tr_selector_in_table).length + 1;
                    record.id = row_id;
                    if (record.id % 2 == 0){
                        record.class_name = "even";
                    }else{
                        record.class_name = "odd";
                    }
                    var tr = Hogan.compile($("#template-tr").html()).render(record);
                    var target_table_tbody = "#"+table_id+" tbody";
                    $(target_table_tbody).append(tr);
                    $(tr_selector_in_table).find(".row-edit").each(function(idx,el){bind_click_event_to_edit(el);});
                    bind_click_event_to_row_buttons({"new_row":true});
                    
                    var msg = Hogan.compile($("#alert_message_template").html());
                    $(".messages").append(msg.render({type:"success",message:"Add the rule successfully"}));                
                    $("#add-rule-modal").modal("hide");
                    $("#add-rule-modal").remove();  
                }           
            });         
        });
        
    }
    
    
    function bind_click_event_to_edit(el){
        $(el).off("click");
        $(el).on("click",function(e){
            e.stopPropagation();
            e.preventDefault();
            var tr = $(this).closest("tr");
            var row_data = get_data_from_table_row(tr);
            var tmpl_id = "#template-rule";
            var tmpl = Hogan.compile($(tmpl_id).html());
            var modal_data = {modal_id:"edit-rule-modal",title:"Edit Rule",save:"Update", close:"Close",btn_id:"edit-rule"};
            var el = tmpl.render($.extend(modal_data,row_data));
            $("#table_modal_wrapper").empty();
            $(el).appendTo("#table_modal_wrapper");
            $.each(row_data,function(idx,value){
                if($.inArray(idx,["protocol","action","log","state_new","state_invalid","state_established","state_related"] != -1)){                    
                    $("#table_modal_wrapper select[name="+idx+"]").find("option[value="+value+"]").attr("selected",true);
                }
            });            
            $("#edit-rule-modal").modal("show");
            $("#edit-rule").click(function(e){
                e.stopPropagation();
                e.preventDefault();
                var record = get_data_from_modal();
                if(validator.do_validation(record)){
                    record.id = row_data.id;
                    if(record.id % 2 == 0){
                        record.class_name = "even";
                    }else{
                        record.class_name = "odd";
                    }
                    var tr_update = Hogan.compile($("#template-tr").html()).render(record);
                    tr.replaceWith(tr_update);  
                    $("table").find(".row-edit").each(function(idx,el){bind_click_event_to_edit(el);});
                    var msg = Hogan.compile($("#alert_message_template").html());
                    $(".messages").append(msg.render({type:"success",message:"Edit the rule successfully"}));                               
                    $("#edit-rule-modal").modal("hide");
                    $("#edit-rule-modal").remove(); 
                }               
            });                                 
        });         
    }
    function init_table_edit_rule_action(table_id){
        var edit_rule_action_selector = "#"+table_id+" .row-edit";
        $(edit_rule_action_selector).each(function(idx,el){
            bind_click_event_to_edit(el);
        });
        
    }
    
    function gateway_firewall_init(){
        var tables = $("table").map(function(idx,el){return $(el).attr("id");});
        $.each(tables,function(idx,el){
            init_table_add_rule_action(el);
            init_table_edit_rule_action(el);
        });         
    }
    
    $(document).ready(function(){
        gateway_firewall_init();
    });
    
var validator = {
    messages: {
        ip: "Please enter valid IP address or subnet",
        port: "The port must be number"
    },
    number: function(value) {
        return /^-?(?:\d+|\d{1,3}(?:,\d{3})+)(?:\.\d+)?$/.test(value);
    },
    ip:function(value){
        return /^(25[0-5]|2[0-4]\d|[01]?\d\d?)\.(25[0-5]|2[0-4]\d|[01]?\d\d?)\.(25[0-5]|2[0-4]\d|[01]?\d\d?)\.(25[0-5]|2[0-4]\d|[01]?\d\d?)$/i.test(value);
    },
    port:function(value){
        var port_ranges = value.split(',');
        for (var i=0; i<port_ranges.length; i++){
            if (!/^\d+(\-\d+)?$/.test(port_ranges[i])){
                this.messages.port="The port range is not a valid:'"+port_ranges[i]+"'";
                return false;
            }
            var ports = port_ranges[i].split("-");
            for (var j=0; j< ports.length; j++){
                var port=ports[j];
                if (port<0 || port>65535){
                    this.messages.port="The port number is out of range [0-65535]:'"+port+"'";
                    return false;
                }
            }
            if (ports.length == 2 && parseInt(ports[0])>=parseInt(ports[1])){
                this.messages.port="the former should be smaller than the latter :'"+port_ranges[i]+"'";
                return false;
            }
        }
        return true;
    },
    validate_ip:function(value){
        if(!$.trim(value)){
            return true;
        }
        if($.inArray($.trim(value),network_groups) == -1){
            if(!this.ip(value)){
                return false;
            }
        }
        return true;
    },
    validate_port:function(value){
        if(!$.trim(value)){
            return true;
        }        
        if(!this.port(value)){
            return false;
        }
        return true;
    },
    
    do_validation:function(record){
        var source_network = record.source_network;
        if(!this.validate_ip(source_network)){
            var msg = Hogan.compile($("#alert_message_template").html());
            $("#source_network").append(msg.render({type:"error",message:this.messages.ip}));
            return false;
        }
        
        var source_port = record.source_port;
        if(!this.validate_port(source_port)){
            var msg = Hogan.compile($("#alert_message_template").html());
            $("#source_port").append(msg.render({type:"error",message:this.messages.port}));
            return false;
        }
        
        var destination_network = record.destination_network;
        if(!this.validate_ip(destination_network)){
            var msg = Hogan.compile($("#alert_message_template").html());
            $("#destination_network").append(msg.render({type:"error",message:this.messages.ip}));
            return false;
        }
                
        var destination_port = record.destination_port;
        if(!this.validate_port(destination_port)){
            var msg = Hogan.compile($("#alert_message_template").html());
            $("#destination_port").append(msg.render({type:"error",message:this.messages.port}));
            return false;
        }
        return true;
    }
};  
</script>

{% load horizon %}
<script type="text/html" id="template-tr">
{% jstemplate %}
    <tr class="[[class_name]]" data-display="[[name]]" data-object-id="[[id]]" >        
        <td class="sortable normal_column">[[protocol]]</td>        
        <td class="sortable normal_column">[[source_network]]</td>
        <td class="sortable normal_column">[[source_port]]</td>
        <td class="sortable normal_column">[[destination_network]]</td>
        <td class="sortable normal_column">[[destination_port]]</td>
        <td class="hide sortable normal_column">[[action]]</td>
        <td class="sortable normal_column">[[log]]</td>
        <td class="hide sortable normal_column">[[state_new]]</td>
        <td class="hide sortable normal_column">[[state_invalid]]</td>
        <td class="hide sortable normal_column">[[state_established]]</td>
        <td class="hide sortable normal_column">[[state_related]]</td>      
        <td class="actions_column">
            <button class="btn btn-default row-edit"><span class="glyphicon glyphicon-edit"></span></button>
            <button class="btn btn-default raise-priority"><span class="glyphicon glyphicon-circle-arrow-up"></span></button>
            <button class="btn btn-default lower-priority"><span class="glyphicon glyphicon-circle-arrow-down"></span></button>
            <button class="btn btn-default delete-rule"><span class="glyphicon glyphicon-remove-sign"></span></button>
        </td>
    </tr>
{% endjstemplate %}
</script>

<script type="text/html" id="template-rule">
{% jstemplate %}
<div id="[[modal_id]]" class="modal">
    <div class="modal-dialog">
        <div class="modal-content"> 
          <div class='modal-header'>
            <a class='close' data-dismiss='modal'>&times;</a>
            <h3>[[title]]</h3>
          </div>
          <div class='modal-body'>
                  <div class="control-group form-field clearfix required">
                    <label for="id_protocol">Protocol:</label>          
                    <span class="help-block" style="display: none;">   </span>
                    <div class="input">
                      <select id="id_protocol" name="protocol">
                        <option value="">Please select</option>
                        <option value="tcp">TCP</option>
                        <option value="udp">UDP</option>
                        <option value="tcp_udp">TCP-UDP</option>
                        <option value="icmp">ICMP</option>
                      </select>
                    </div>
                  </div>
                  
                  <div class="control-group form-field clearfix ">
                    <label for="id_source_network">Source:</label>          
                    <span class="help-block" style="display: block;">
                        Please select the network group or enter the IP address and port
                        <br>vm_sl_public_subnet is a static public subnet allocated from softlayer portal by IBM
                        <br>vm_sl_private_subnet is a portable private subnet allocated from softlayer portal by IBM
                        <br>vm_customer_subnet is a customer preferred subnet. It should be optionally specified in on-boarding form.
                        <br>vm_openvpn_subnet is the shared flat subnets provided by IBM
                    </span>
                    <div class="input" id="source_network">
                      <input id="id_source_network" name="source_network" type="text" list="network" value="[[source_network]]">
                    </div>
                    <datalist id="network">
                        <option value="vm_sl_public_subnet">
                        <option value="vm_openvpn_subnet">
                        <option value="vm_customer_subnet">
                        <option value="vm_sl_private_subnet">
                    </datalist>
                  </div>
        
                  <div class="control-group form-field clearfix ">
                    <label for="id_source_network_port">Source Port:</label>          
                    <span class="help-block" style="display: block;">Please enter the port number or hyphen-separated range of port numbers, for example, 1001-1050. <br>You can also  use a combination of these formats in a comma-separated list, for example ,22,80,443,1001-1005</span>
                    <div class="input" id="source_port">
                      <input id="id_source_network_port" name="source_port" type="text" value="[[source_port]]">
                    </div>
                  </div>
                  
                  <div class="control-group form-field clearfix ">
                    <label for="id_destination_network">Destination:</label>            
                    <span class="help-block" style="display: block;">Please select the network group or enter the IP address and port</span>
                    <div class="input" id="destination_network">
                      <input id="id_destination_network" name="destination_network" list="network" type="text" value="[[destination_network]]">
                    </div>
                  </div>
                  
                  <div class="control-group form-field clearfix ">
                    <label for="id_destination_network_port">Destination Port:</label>            
                    <span class="help-block" style="display: block;">Please enter the port number or hyphen-separated range of port numbers, for example, 1001-1050. <br>You can also  use a combination of these formats in a comma-separated list, for example ,22,80,443,1001-1005</span>
                    <div class="input" id="destination_port">
                      <input id="id_destination_network_port" name="destination_port" type="text" value="[[destination_port]]">
                    </div>
                  </div>
                  <div class="row-fluid">
                      <div class="col-sm-6">
                        <label for="id_action">Action:</label>     
                        <div class="input">
                          <select id="id_action" name="action">
                            <option value="accept">accept</option>
                            <option value="drop">drop</option>
                          </select>
                        </div>
                      </div>
                      
                      <div class="col-sm-6">
                        <label for="id_log">Log:</label>                         
                        <div class="input"> 
                          <select id="id_log" name="log">
                            <option value="">Please select</option>
                            <option value="enable">enable</option>
                            <option value="disable">disable</option>
                          </select>           
                        </div>
                      </div>
                </div>
                <fieldset style="display:inline-block;width:100%;">
                  <legend style="font-size: 13px;font-weight: bold;margin-bottom: 18px;">State</legend>
                  <div class="row-fluid">          
                      <div class="col-sm-6">
                        <label for="id_state_new">New:</label>    
                        <div class="input">
                          <select id="id_state_new" name="state_new">
                            <option value="">Please select</option>
                            <option value="enable">enable</option>
                            <option value="disable">disable</option>
                          </select>               
                        </div>
                      </div>
                      
                      <div class="col-sm-6">
                        <label for="id_state_invalid">Invalid:</label>   
                        <div class="input">
                          <select id="id_state_invalid" name="state_invalid">
                            <option value="">Please select</option>
                            <option value="enable">enable</option>
                            <option value="disable">disable</option>
                          </select>               
                        </div>
                      </div>
                  </div>
                  <div class="row-fluid">
                      <div class="col-sm-6">
                        <label for="id_state_established">Established:</label> 
                        <div class="input">
                          <select id="id_state_established" name="state_established">
                            <option value="">Please select</option>
                            <option value="enable">enable</option>
                            <option value="disable">disable</option>
                          </select>               
                        </div>
                      </div>
                      <div class="col-sm-6">
                        <label for="id_state_related">Related:</label>            
                        <span class="help-block" style="display: none;">   </span>
                        <div class="input">
                          <select id="id_state_related" name="state_related">
                            <option value="">Please select</option>
                            <option value="enable">enable</option>
                            <option value="disable">disable</option>
                          </select>                   
                        </div>
                      </div>
                  </div>
              </fieldset>
          </div>
          <div class='modal-footer'>
            <a href='#' class='btn btn-default cancel' data-dismiss='modal'>[[close]]</a>
            <a href='#' id="[[btn_id]]" class='btn btn-primary'>[[save]]</a>
          </div>
     </div>
  </div>
</div>
{% endjstemplate %}
</script>

<div id="table_modal_wrapper">
</div>
{% endblock %}

```

### The view codes:

```
class DetailView(TemplateView):
    template_name = 'project/gateway_firewalls/firewall.html'
    
    def get(self,request,*args,**kwargs):
        firewall_id = self.kwargs['id']
        
        try:
            vpn_api = util.getVPNAPI(request.user.username)
            service_list = vpn_api.getVpnSiteList(util.CI_index)
        except Exception as e:
            messages.error(self.request,str(e))
            service_list = []
        
        tables = util.get_tables(service_list)  
          
        if str(firewall_id) == "0":
            self.firewall= util.transform_dynamic_data({"name":"","description":"","firewallDetail":{},"tables":tables})
            self.firewall["mode"] = "create"
        else:
            try:
                fw_api = util.getFwAPI(request.user.username)
                result = fw_api.getFirewall(util.CI_index,firewall_id)
                result["tables"] = tables
                self.firewall = util.transform_dynamic_data(result)
            except Exception as e:
                messages.error(self.request,str(e))
                self.firewall = util.transform_dynamic_data({"name":"","description":"","firewallDetail":{},"tables":tables})
            self.firewall["mode"] = "update" 
        
        return super(DetailView,self).get(request,*args,**kwargs)
        
    def get_context_data(self,**kwargs):
        context = super(DetailView,self).get_context_data(**kwargs)
        context['firewall_name'] = self.firewall['name']
        context['firewall_desc'] = self.firewall['description']
        context['mode'] = self.firewall['mode']
        context['CI_index'] = util.CI_index
        context['firewallDetail'] = self.firewall['firewallDetail']
        return context
    
    def post(self,request,*args, **kwargs):
        try:
            id = kwargs["id"]            
            if str(id) == "0":
                data = {}
                action = "create"
            else:
                data = {"_id":kwargs["id"]}
                action = "update"
            data.update(json.loads(request.POST["firewall"]))
            fw_api = util.getFwAPI(request.user.username)
            if action == "create":
                fw_api.createFirewall(util.CI_index,data)
                msg = "Create the firewall successfully"
            else:
                fw_api.updateFirewall(util.CI_index,data)
                msg = "Update the firewall successfully"
        except Exception as e:
            LOG.error(e)
            msg = str(e)
        return HttpResponse(msg)
```