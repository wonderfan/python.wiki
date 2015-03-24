### The Template Code Snippet

```
{% load i18n %}
 <div class="workflow modal">
  <form  action="{{ form_action }}"  id="vpn_service_form" method="POST" enctype="multipart/form-data">
    {% csrf_token %}
    <input type="hidden" name="vpn_type" id="vpn_type" value="router_vpn"/>
    <div class="modal-dialog">
      <div class="modal-content">
        <div class="modal-header">
        {% block modal-header %}
          <a href="#" class="close" data-dismiss="modal">&times;</a>
          <h3>{{ name }}</h3>
        {% endblock %}
        </div>
        <div class="modal-body clearfix">
        {% block modal-body %}
            
          <div class="form-horizontal" id="vpn_type_selection">
            <div class="form-group">    
            <label for="vpn_options" class="label-control col-md-4">Please choose the VPN type</label>
            <div class="col-md-8">
                <select class="form-control" name="vpn_options" id="vpn_options" >
                    <option value="default">Select Your VPN type</option>
                    <option value="router_vpn">Router</option>
                    <option value="policy_vpn">Policy</option>
                </select>
            </div>
           </div>
          </div>
          
          <div class="tab-content">
              <fieldset id="router_vpn" class="tab-pane">
                <div class="row">
                    <div class="col-md-4"><label class="control-label  required" for="id_router_name">Name</label></div>
                    <div class="col-md-8"><input class="form-control" id="id_router_name" maxlength="6" name="router_name" type="text"> </div>
                    <div class="col-md-4"><label class="control-label  required" for="id_router_description">Description</label></div>
                    <div class="col-md-8"><input class="form-control" id="id_router_description" maxlength="80" name="router_description" type="text"> </div>
                    <div class="col-md-4"><label class="control-label  required" for="id_local_subnet">Local Subnet</label></div>
                    <div class="col-md-8"><input class="form-control" id="id_local_subnet" name="local_subnet" type="text"></div>
                    <div class="col-md-4"><label class="control-label  required" for="id_customer_subnet">Customer Subnet</label></div>
                    <div class="col-md-8"><input class="form-control" id="id_customer_subnet" name="customer_subnet" type="text"></div>                 
                </div>          
              </fieldset>
              
              <fieldset id="policy_vpn" class="tab-pane">               
                <div class="row">
                    <div class="col-md-4"><label class="control-label  required" for="id_policy_name">Name</label></div>
                    <div class="col-md-8"><input class="form-control" id="id_polidy_name" maxlength="6" name="policy_name" type="text"> </div>
                    <div class="col-md-4"><label class="control-label  required" for="id_policy_description">Description</label></div>
                    <div class="col-md-8"><input class="form-control" id="id_policy_description" maxlength="80" name="policy_description" type="text"> </div>
                </div>
                <div class="row">
                    <table id="policy-table" class="table" style="margin-bottom:5px; margin-top:5px;">
                       <tr>
                        <td class="col-md-2">Local IP</td>
                        <td class="col-md-3"><input class="form-control" name="local_ip_1" type="text" /></td>
                        <td class="col-md-2">Remote IP</td>
                        <td class="col-md-3"><input class="form-control" name="remote_ip_1" type="text" /></td>
                        <td class="col-md-2"><span class="glyphicon glyphicon-plus-sign btn-lg row-add"></span><span class="glyphicon glyphicon-minus-sign btn-lg row-remove"></span></td>
                        </tr>
                    </table>
                </div>
              </fieldset>
          </div>
        {% endblock %}
        </div>
        <div class="modal-footer">
            <input class="btn btn-primary pull-right" id="vpn_service_btn" type="submit" value="submit" />
            <a class="btn btn-default secondary cancel close">{% trans "Cancel" %}</a>
        </div>
      </div>
    </div>
  </form>
</div>
<script type="text/javascript" charset="utf-8">
    $(document).ready(function(){
        $("#vpn_options").change(function(){
            $("fieldset").removeClass("active");
            var select = $("#vpn_options option:selected").val();           
            $("#"+select).addClass("active");
            $("#vpn_type").val(select);
        });
       
       $("span.row-add").click(function(){
            var tr = $(this).closest("tr");
            var $row = $(tr).clone(true);
            var length = $("#policy-table tr").length + 1;
            $($row).find('input[name^=local_ip]').attr('name','local_ip_'+length).val('');
            $($row).find('input[name^=remote_ip]').attr('name','remote_ip_'+length).val('');
            $("#policy-table").append($row);
       });
       
       $("span.row-remove").click(function(){
            var length = $("#policy-table tr").length;
            if(length > 1){
                $(this).closest("tr").remove();
            }
       });
       
       $("#vpn_service_btn").click(function(evt){
            evt.preventDefault();
            $(".alert").remove();
            var vpn_type = $("#vpn_options option:selected").val();
            var msg = Hogan.compile($("#alert_message_template").html());
            if(vpn_type == "default"){              
                $("#vpn_type_selection").append(msg.render({type:"danger",message:"Please select the vpn type"}));
                return false;
            }
            if(vpn_type == "router_vpn"){
                router_name = $("#id_router_name").val();
                if(!(/^vti(0|[1-9][0-9]{0,2})$/.test(router_name))){
                    $("#id_router_name").closest("div").append(msg.render({type:"danger",message:"The name field allow only vti0 to vti999"}));
                    return false;
                }
            }

            $("#vpn_service_form").submit();

       });
       
    });
</script>
```

### The View Layer

```
class NewVPNServiceView(TemplateView):
    template_name = 'project/gateway_vpn/router_policy_vpn.html'
    success_url = "horizon:project:gateway_vpn:index"
    
    def get_context_data(self,**kwargs):
        context = super(NewVPNServiceView,self).get_context_data(**kwargs)
        context['name'] = _('Add VPN Service')
        context['form_action'] = urlresolvers.reverse("horizon:project:gateway_vpn:addvpnservice")
        return context
        
    def get(self,request, *args, **kwargs):
        context = self.get_context_data(**kwargs)
        return self.render_to_response(context)
    
    def post(self,request,*args,**kwargs):
        vpn = {}
        vpn_type = request.POST['vpn_options']
        if vpn_type == 'policy_vpn':
            name = request.POST['policy_name']
            description = request.POST['policy_description']
            tunnels = []
            k = 1
            for key,value in request.POST.iteritems():
                if key is not None and key.startswith('local_ip'):
                    policy = {}
                    policy['id'] = k
                    policy['local'] = value
                    remote_key = key.replace('local','remote')
                    policy['remote'] = request.POST.get(remote_key,"")
                    tunnels.append(policy)
                    k = k + 1
                    
            vpn['name'] = name
            vpn['description'] = description
            vpn['vpn_type'] = 'policy'
            vpn['tunnels'] = tunnels
        else :
            vpn['name'] = request.POST['router_name']
            vpn['description'] = request.POST['router_description']
            vpn['vpn_type'] = 'router'
            vpn['local_subnet'] = request.POST['local_subnet']
            vpn['customer_subnet'] = request.POST['customer_subnet']

        try:
            gvpn.vpnservice_create(request, **vpn)
            messages.success(self.request,"Add the VPN service successfully")
        except Exception as e:
            messages.error(self.request,str(e))     
        return shortcuts.redirect(urlresolvers.reverse(self.success_url))
```