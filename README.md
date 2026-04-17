--[[ PAINEL COMPLETO - BOTÃO FLUTUANTE + / - (TOGGLE) --]]
if game:GetService("RunService"):IsServer() then return end
local p=game.Players.LocalPlayer
local g=Instance.new("ScreenGui")
g.Name="BypassPanel"
g.Parent=p:WaitForChild("PlayerGui")
g.ResetOnSpawn=false
local U=game:GetService("UserInputService")
local T=game:GetService("TweenService")
local R=game:GetService("RunService")
local PL=game:GetService("Players")
local a,hs,vis,os,ha,hl,dark,hue=false,1,{},{},false,{},true,0
local btn=nil
-- CRIAR PAINEL PRINCIPAL
local m=Instance.new("Frame")
m.Size=UDim2.new(0,310,0,450)
m.Position=UDim2.new(0.5,-155,0.5,-225)
m.BackgroundColor3=Color3.fromRGB(18,18,26)
m.BorderSizePixel=0
m.Parent=g
m.Visible=true  -- começa aberto
-- Bordas e sombra
local s=Instance.new("UIStroke")
s.Color=Color3.fromRGB(220,40,40)
s.Thickness=2
s.Transparency=0.15
s.Parent=m
local s2=Instance.new("UIStroke")
s2.Color=Color3.fromRGB(255,60,60)
s2.Thickness=1
s2.Transparency=0.5
s2.Parent=m
local c=Instance.new("UICorner")
c.CornerRadius=UDim.new(0,12)
c.Parent=m
Instance.new("UIShadow").Parent=m
-- Barra superior
local t=Instance.new("Frame")
t.Size=UDim2.new(1,0,0,46)
t.BackgroundColor3=Color3.fromRGB(35,25,25)
t.BorderSizePixel=0
t.Parent=m
local tc=Instance.new("UICorner")
tc.CornerRadius=UDim.new(0,12)
tc.Parent=t
local ra=Instance.new("Frame")
ra.Size=UDim2.new(1,0,0,3)
ra.Position=UDim2.new(0,0,1,-3)
ra.BackgroundColor3=Color3.fromRGB(220,40,40)
ra.BorderSizePixel=0
ra.Parent=t
local il=Instance.new("TextLabel")
il.Size=UDim2.new(0,40,1,0)
il.BackgroundTransparency=1
il.Text="🎯"
il.TextColor3=Color3.fromRGB(255,80,80)
il.TextSize=20
il.Font=Enum.Font.GothamBold
il.Parent=t
local ti=Instance.new("TextLabel")
ti.Size=UDim2.new(1,-90,1,0)
ti.Position=UDim2.new(0,43,0,0)
ti.BackgroundTransparency=1
ti.Text="BYPASS PAINEL"
ti.TextColor3=Color3.fromRGB(255,255,255)
ti.TextSize=14
ti.Font=Enum.Font.GothamBold
ti.TextXAlignment=Enum.TextXAlignment.Left
ti.Parent=t
-- Botão fechar (X) dentro do painel
local closeBtn=Instance.new("TextButton")
closeBtn.Size=UDim2.new(0,32,0,32)
closeBtn.Position=UDim2.new(1,-40,0,7)
closeBtn.BackgroundColor3=Color3.fromRGB(50,35,35)
closeBtn.Text="✕"
closeBtn.TextColor3=Color3.fromRGB(255,255,255)
closeBtn.TextSize=16
closeBtn.Font=Enum.Font.GothamBold
closeBtn.AutoButtonColor=false
closeBtn.Parent=t
local closeCrn=Instance.new("UICorner")
closeCrn.CornerRadius=UDim.new(0,8)
closeCrn.Parent=closeBtn
local closeStr=Instance.new("UIStroke")
closeStr.Color=Color3.fromRGB(220,40,40)
closeStr.Thickness=1
closeStr.Transparency=0.5
closeStr.Parent=closeBtn
-- ScrollingFrame
local sc=Instance.new("ScrollingFrame")
sc.Size=UDim2.new(1,-16,1,-62)
sc.Position=UDim2.new(0,8,0,54)
sc.BackgroundTransparency=1
sc.CanvasSize=UDim2.new(0,0,0,480)
sc.ScrollBarThickness=3
sc.ScrollBarImageColor3=Color3.fromRGB(220,40,40)
sc.Parent=m
local lay=Instance.new("UIListLayout")
lay.Padding=UDim.new(0,10)
lay.SortOrder=Enum.SortOrder.LayoutOrder
lay.Parent=sc
lay:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function() sc.CanvasSize=UDim2.new(0,0,0,lay.AbsoluteContentSize.Y+20) end)
-- FUNÇÕES AUXILIARES
local function sec(txt,ico)
local s=Instance.new("Frame")
s.Size=UDim2.new(1,0,0,120)
s.BackgroundColor3=Color3.fromRGB(28,28,38)
s.BackgroundTransparency=0.25
s.BorderSizePixel=0
local cr=Instance.new("UICorner")
cr.CornerRadius=UDim.new(0,8)
cr.Parent=s
local st=Instance.new("UIStroke")
st.Color=Color3.fromRGB(220,40,40)
st.Thickness=0.5
st.Transparency=0.7
st.Parent=s
local h=Instance.new("Frame")
h.Size=UDim2.new(1,0,0,34)
h.BackgroundTransparency=1
h.Parent=s
local ic=Instance.new("TextLabel")
ic.Size=UDim2.new(0,34,1,0)
ic.BackgroundTransparency=1
ic.Text=ico
ic.TextColor3=Color3.fromRGB(255,80,80)
ic.TextSize=16
ic.Parent=h
local tl=Instance.new("TextLabel")
tl.Size=UDim2.new(1,-40,1,0)
tl.Position=UDim2.new(0,37,0,0)
tl.BackgroundTransparency=1
tl.Text=txt
tl.TextColor3=Color3.fromRGB(220,220,240)
tl.TextSize=13
tl.Font=Enum.Font.GothamBold
tl.TextXAlignment=Enum.TextXAlignment.Left
tl.Parent=h
local d=Instance.new("Frame")
d.Size=UDim2.new(1,-16,0,1)
d.Position=UDim2.new(0,8,0,34)
d.BackgroundColor3=Color3.fromRGB(220,40,40)
d.BackgroundTransparency=0.6
d.BorderSizePixel=0
d.Parent=s
return s end
local function tog(sec,txt,y,cb)
local f=Instance.new("Frame")
f.Size=UDim2.new(1,-16,0,38)
f.Position=UDim2.new(0,8,0,y)
f.BackgroundTransparency=1
f.Parent=sec
local l=Instance.new("TextLabel")
l.Size=UDim2.new(0.65,0,1,0)
l.BackgroundTransparency=1
l.Text=txt
l.TextColor3=Color3.fromRGB(200,200,215)
l.TextSize=12
l.Font=Enum.Font.Gotham
l.TextXAlignment=Enum.TextXAlignment.Left
l.Parent=f
local b=Instance.new("TextButton")
b.Size=UDim2.new(0,52,0,28)
b.Position=UDim2.new(1,-58,0.5,-14)
b.BackgroundColor3=Color3.fromRGB(55,45,45)
b.Text="OFF"
b.TextColor3=Color3.fromRGB(255,255,255)
b.TextSize=11
b.Font=Enum.Font.GothamBold
b.AutoButtonColor=false
b.Parent=f
local cr=Instance.new("UICorner")
cr.CornerRadius=UDim.new(1,0)
cr.Parent=b
local st=Instance.new("UIStroke")
st.Color=Color3.fromRGB(220,40,40)
st.Thickness=0.5
st.Transparency=0.6
st.Parent=b
local act=false
b.MouseButton1Click:Connect(function()
act=not act
local col=act and Color3.fromRGB(80,140,220) or Color3.fromRGB(55,45,45)
T:Create(b,TweenInfo.new(0.2),{BackgroundColor3=col}):Play()
b.Text=act and "ON" or "OFF"
if cb then cb(act) end end)
return b end
local function slid(sec,txt,minv,maxv,init,suf,y,cb)
local f=Instance.new("Frame")
f.Size=UDim2.new(1,-16,0,52)
f.Position=UDim2.new(0,8,0,y)
f.BackgroundTransparency=1
f.Parent=sec
local l=Instance.new("TextLabel")
l.Size=UDim2.new(1,0,0,18)
l.BackgroundTransparency=1
l.Text=txt
l.TextColor3=Color3.fromRGB(200,200,215)
l.TextSize=12
l.Font=Enum.Font.Gotham
l.TextXAlignment=Enum.TextXAlignment.Left
l.Parent=f
local cf=Instance.new("Frame")
cf.Size=UDim2.new(1,0,0,30)
cf.Position=UDim2.new(0,0,0,20)
cf.BackgroundTransparency=1
cf.Parent=f
local m=Instance.new("TextButton")
m.Size=UDim2.new(0,42,0,30)
m.Position=UDim2.new(0,0,0,0)
m.BackgroundColor3=Color3.fromRGB(50,40,40)
m.Text="−"
m.TextColor3=Color3.fromRGB(255,100,100)
m.TextSize=20
m.Font=Enum.Font.GothamBold
m.AutoButtonColor=false
m.Parent=cf
local mc=Instance.new("UICorner")
mc.CornerRadius=UDim.new(0,6)
mc.Parent=m
local vl=Instance.new("TextLabel")
vl.Size=UDim2.new(0,74,0,30)
vl.Position=UDim2.new(0.5,-37,0,0)
vl.BackgroundColor3=Color3.fromRGB(38,38,48)
vl.Text=string.format("%.1f",init)..suf
vl.TextColor3=Color3.fromRGB(255,100,100)
vl.TextSize=13
vl.Font=Enum.Font.GothamBold
vl.Parent=cf
local vc=Instance.new("UICorner")
vc.CornerRadius=UDim.new(0,6)
vc.Parent=vl
local p=Instance.new("TextButton")
p.Size=UDim2.new(0,42,0,30)
p.Position=UDim2.new(1,-42,0,0)
p.BackgroundColor3=Color3.fromRGB(50,40,40)
p.Text="+"
p.TextColor3=Color3.fromRGB(255,100,100)
p.TextSize=20
p.Font=Enum.Font.GothamBold
p.AutoButtonColor=false
p.Parent=cf
local pc=Instance.new("UICorner")
pc.CornerRadius=UDim.new(0,6)
pc.Parent=p
local cur=init
local function upd(delta)
local n=math.clamp(cur+delta,minv,maxv)
if n~=cur then cur=n;vl.Text=string.format("%.1f",cur)..suf;if cb then cb(cur) end end end
m.MouseButton1Click:Connect(function() upd(-0.5);T:Create(m,TweenInfo.new(0.1),{Size=UDim2.new(0,44,0,32)}):Play();task.wait(0.05);T:Create(m,TweenInfo.new(0.1),{Size=UDim2.new(0,42,0,30)}):Play() end)
p.MouseButton1Click:Connect(function() upd(0.5);T:Create(p,TweenInfo.new(0.1),{Size=UDim2.new(0,44,0,32)}):Play();task.wait(0.05);T:Create(p,TweenInfo.new(0.1),{Size=UDim2.new(0,42,0,30)}):Play() end)
m.MouseEnter:Connect(function() T:Create(m,TweenInfo.new(0.2),{BackgroundColor3=Color3.fromRGB(70,55,55)}):Play() end)
m.MouseLeave:Connect(function() T:Create(m,TweenInfo.new(0.2),{BackgroundColor3=Color3.fromRGB(50,40,40)}):Play() end)
p.MouseEnter:Connect(function() T:Create(p,TweenInfo.new(0.2),{BackgroundColor3=Color3.fromRGB(70,55,55)}):Play() end)
p.MouseLeave:Connect(function() T:Create(p,TweenInfo.new(0.2),{BackgroundColor3=Color3.fromRGB(50,40,40)}):Play() end)
return vl end
-- CRIA BOTÃO FLUTUANTE + / -
local function createFloatButton()
if btn then return end
local b=Instance.new("TextButton")
b.Size=UDim2.new(0,55,0,55)
b.Position=UDim2.new(1,-75,1,-75)
b.BackgroundColor3=Color3.fromRGB(220,40,40)
b.Text="-"
b.TextColor3=Color3.fromRGB(255,255,255)
b.TextSize=32
b.Font=Enum.Font.GothamBold
b.AutoButtonColor=false
b.Parent=g
local circ=Instance.new("UICorner")
circ.CornerRadius=UDim.new(1,0)
circ.Parent=b
Instance.new("UIShadow").Parent=b
-- Arrasto
local ds,dr=false,nil
b.InputBegan:Connect(function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dr=true;ds=i.Position end end)
U.InputChanged:Connect(function(i) if dr and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local d=i.Position-ds;b.Position=b.Position+UDim2.new(0,d.X,0,d.Y);ds=i.Position end end)
U.InputEnded:Connect(function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dr=false end end)
-- Toggle do painel
b.MouseButton1Click:Connect(function()
m.Visible=not m.Visible
b.Text=m.Visible and "-" or "+"
end)
return b
end
-- FUNÇÕES DO SCRIPT (Hitbox, Highlight, Tema)
local function applyHitbox() for _,pl in pairs(PL:GetPlayers()) do if pl~=p and pl.Character then local h=pl.Character:FindFirstChild("Head") if h then if a then if not os[pl] then os[pl]=h.Size end;h.Size=os[pl]*hs elseif os[pl] then h.Size=os[pl] end end end end end
local function updateVis() for _,pl in pairs(PL:GetPlayers()) do if pl~=p and pl.Character then local h=pl.Character:FindFirstChild("Head") if h then if vis[pl.Character] then vis[pl.Character]:Destroy();vis[pl.Character]=nil end;if a then local b=Instance.new("SelectionBox");b.Adornee=h;b.Color3=Color3.fromRGB(255,0,0);b.LineThickness=0.12;b.Transparency=0.3;b.Parent=g;vis[pl.Character]=b end end end end end
local cam=workspace.CurrentCamera
local function updateHighlights() if not ha then return end;hue=(hue+0.01)%1;local col=Color3.fromHSV(hue,1,1);for _,pl in pairs(PL:GetPlayers()) do if pl~=p and pl.Character and pl.Character:FindFirstChild("HumanoidRootPart") then local hrp=pl.Character.HumanoidRootPart;local pos,on=cam:WorldToScreenPoint(hrp.Position);if on and pos.Z>0 then if not hl[pl] then local hh=Instance.new("Highlight");hh.Adornee=pl.Character;hh.FillTransparency=1;hh.OutlineColor=col;hh.OutlineTransparency=0.15;hh.DepthMode=Enum.HighlightDepthMode.AlwaysOnTop;hh.Parent=g;hl[pl]=hh else hl[pl].OutlineColor=col end elseif hl[pl] then hl[pl]:Destroy();hl[pl]=nil end end end end
local function toggleTheme() dark=not dark;if dark then m.BackgroundColor3=Color3.fromRGB(18,18,26);t.BackgroundColor3=Color3.fromRGB(35,25,25);for _,s in pairs(sc:GetChildren()) do if s:IsA("Frame") and s.Name~="UIListLayout" then s.BackgroundColor3=Color3.fromRGB(28,28,38) end end else m.BackgroundColor3=Color3.fromRGB(240,240,248);t.BackgroundColor3=Color3.fromRGB(245,235,235);for _,s in pairs(sc:GetChildren()) do if s:IsA("Frame") and s.Name~="UIListLayout" then s.BackgroundColor3=Color3.fromRGB(248,248,255) end end end end
-- CONSTRUIR SEÇÕES
local s1=sec("HITBOX CABEÇA","🎯")
s1.Parent=sc
tog(s1,"Ativar Hitbox Cabeça",42,function(v) a=v;applyHitbox();updateVis() end)
slid(s1,"Tamanho da Hitbox",1,5,1,"x",82,function(v) hs=v;if a then applyHitbox();updateVis() end end)
local s2=sec("HIGHLIGHT RGB","🌈")
s2.Parent=sc
tog(s2,"Destacar Jogadores RGB",42,function(v) ha=v;if not v then for _,h in pairs(hl) do if h then h:Destroy() end end;hl={} end end)
local s3=sec("APARÊNCIA","🎨")
s3.Parent=sc
tog(s3,"Tema Claro / Escuro",42,function() toggleTheme() end)
-- ARRASTAR PAINEL
local ds,dr=false,nil
t.InputBegan:Connect(function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dr=true;ds=i.Position end end)
U.InputChanged:Connect(function(i) if dr and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local d=i.Position-ds;m.Position=m.Position+UDim2.new(0,d.X,0,d.Y);ds=i.Position end end)
U.InputEnded:Connect(function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dr=false end end)
-- BOTÃO FECHAR (X) DENTRO DO PAINEL: apenas fecha o painel e atualiza o botão flutuante
closeBtn.MouseButton1Click:Connect(function()
m.Visible=false
if btn then btn.Text="+" end
end)
-- HOVER EFFECTS
for _,bt in pairs(g:GetDescendants()) do if bt:IsA("TextButton") and bt~=closeBtn and bt~=btn then bt.MouseEnter:Connect(function() T:Create(bt,TweenInfo.new(0.1),{Size=bt.Size+UDim2.new(0,2,0,2)}):Play() end);bt.MouseLeave:Connect(function() T:Create(bt,TweenInfo.new(0.1),{Size=bt.Size-UDim2.new(0,2,0,2)}):Play() end) end end
-- LOOP PRINCIPAL
R.RenderStepped:Connect(updateHighlights)
PL.PlayerAdded:Connect(function(pl) pl.CharacterAdded:Connect(function() task.wait(0.5);if a then applyHitbox();updateVis() end end) end)
-- CRIA O BOTÃO E FINALIZA
btn=createFloatButton()
print("✅ PAINEL COM BOTÃO + / - (TOGGLE) - Painel aberto, botão com '-'")
