<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>安心助贷 - 专业贷款咨询与办理服务</title>
    <!-- 引入Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- 引入Font Awesome图标 -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <!-- 自定义配置 -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#2563eb', // 主色调（蓝色，体现专业可信）
                        secondary: '#f97316', // 辅助色（橙色，突出行动按钮）
                        neutral: '#f3f4f6', // 中性色
                    },
                    fontFamily: {
                        sans: ['Inter', 'system-ui', 'sans-serif'],
                    },
                }
            }
        }
    </script>
    
    <style type="text/tailwindcss">
        @layer utilities {
            .content-auto {
                content-visibility: auto;
            }
            .text-shadow {
                text-shadow: 0 2px 4px rgba(0,0,0,0.1);
            }
            .card-hover {
                transition: all 0.3s ease;
            }
            .card-hover:hover {
                transform: translateY(-5px);
                box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.1);
            }
        }
    </style>
</head>
<body class="font-sans text-gray-800 bg-white">
    <!-- 导航栏 -->
    <header class="sticky top-0 z-50 bg-white shadow-md">
        <div class="container mx-auto px-4 py-3 flex flex-wrap items-center justify-between">
            <!-- Logo -->
            <a href="#" class="flex items-center space-x-2">
                <i class="fa-solid fa-hand-holding-dollar text-primary text-2xl"></i>
                <span class="text-xl font-bold text-gray-900">安心助贷</span>
            </a>
            
            <!-- 导航菜单 - 桌面版 -->
            <nav class="hidden md:flex items-center space-x-8">
                <a href="#home" class="text-gray-700 hover:text-primary font-medium">首页</a>
                <a href="#products" class="text-gray-700 hover:text-primary font-medium">贷款产品</a>
                <a href="#process" class="text-gray-700 hover:text-primary font-medium">申请流程</a>
                <a href="#faq" class="text-gray-700 hover:text-primary font-medium">常见问题</a>
                <a href="#contact" class="text-gray-700 hover:text-primary font-medium">联系我们</a>
            </nav>
            
            <!-- 咨询电话 -->
            <div class="hidden md:flex items-center space-x-4">
                <i class="fa-solid fa-phone-volume text-primary"></i>
                <span class="font-bold text-lg">400-888-9999</span>
            </div>
            
            <!-- 移动端菜单按钮 -->
            <button id="menuBtn" class="md:hidden text-gray-700 focus:outline-none">
                <i class="fa-solid fa-bars text-xl"></i>
            </button>
        </div>
        
        <!-- 移动端导航菜单 -->
        <div id="mobileMenu" class="md:hidden hidden bg-white border-t">
            <div class="container mx-auto px-4 py-2 flex flex-col space-y-3">
                <a href="#home" class="py-2 text-gray-700 hover:text-primary">首页</a>
                <a href="#products" class="py-2 text-gray-700 hover:text-primary">贷款产品</a>
                <a href="#process" class="py-2 text-gray-700 hover:text-primary">申请流程</a>
                <a href="#faq" class="py-2 text-gray-700 hover:text-primary">常见问题</a>
                <a href="#contact" class="py-2 text-gray-700 hover:text-primary">联系我们</a>
                <div class="py-2 flex items-center space-x-2 text-primary">
                    <i class="fa-solid fa-phone"></i>
                    <span class="font-bold">400-888-9999</span>
                </div>
            </div>
        </div>
    </header>

    <!-- 英雄区 -->
    <section id="home" class="bg-gradient-to-r from-primary/90 to-primary text-white py-16 md:py-24">
        <div class="container mx-auto px-4">
            <div class="flex flex-col md:flex-row items-center">
                <div class="md:w-1/2 mb-8 md:mb-0">
                    <h1 class="text-[clamp(2rem,5vw,3.5rem)] font-bold leading-tight text-shadow mb-4">
                        专业助贷服务<br>解决您的资金需求
                    </h1>
                    <p class="text-lg md:text-xl mb-8 text-white/90 max-w-lg">
                        提供个性化贷款方案，低利率、高额度、快审批，全程一对一专业服务，让您贷款更省心、更放心。
                    </p>
                    <div class="flex flex-col sm:flex-row space-y-4 sm:space-y-0 sm:space-x-4">
                        <a href="#apply" class="bg-secondary hover:bg-secondary/90 text-white font-bold py-3 px-8 rounded-lg transition-all text-center">
                            立即申请 <i class="fa-solid fa-arrow-right ml-2"></i>
                        </a>
                        <a href="#contact" class="bg-white/20 hover:bg-white/30 text-white font-bold py-3 px-8 rounded-lg transition-all backdrop-blur-sm text-center">
                            免费咨询 <i class="fa-solid fa-headset ml-2"></i>
                        </a>
                    </div>
                </div>
                <div class="md:w-1/2">
                    <img src="https://picsum.photos/id/3/600/400" alt="助贷服务" class="rounded-lg shadow-2xl w-full h-auto">
                </div>
            </div>
        </div>
    </section>

    <!-- 核心优势 -->
    <section class="py-16 bg-neutral">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold text-center mb-12">我们的核心优势</h2>
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                <div class="bg-white p-6 rounded-lg shadow-md text-center card-hover">
                    <i class="fa-solid fa-clock text-primary text-4xl mb-4"></i>
                    <h3 class="text-xl font-bold mb-2">快速审批</h3>
                    <p class="text-gray-600">最快24小时完成审批，资金快速到账</p>
                </div>
                <div class="bg-white p-6 rounded-lg shadow-md text-center card-hover">
                    <i class="fa-solid fa-percent text-primary text-4xl mb-4"></i>
                    <h3 class="text-xl font-bold mb-2">低息费率</h3>
                    <p class="text-gray-600">对比多家银行，为您选择最优利率方案</p>
                </div>
                <div class="bg-white p-6 rounded-lg shadow-md text-center card-hover">
                    <i class="fa-solid fa-shield-halved text-primary text-4xl mb-4"></i>
                    <h3 class="text-xl font-bold mb-2">安全可靠</h3>
                    <p class="text-gray-600">正规资质，全程透明，保护您的信息安全</p>
                </div>
                <div class="bg-white p-6 rounded-lg shadow-md text-center card-hover">
                    <i class="fa-solid fa-user-tie text-primary text-4xl mb-4"></i>
                    <h3 class="text-xl font-bold mb-2">一对一服务</h3>
                    <p class="text-gray-600">专业顾问全程跟进，解答您的所有疑问</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 贷款产品 -->
    <section id="products" class="py-16">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold text-center mb-12">热门贷款产品</h2>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- 产品1 -->
                <div class="border rounded-lg overflow-hidden shadow-md card-hover">
                    <div class="bg-primary/10 p-4">
                        <h3 class="text-xl font-bold text-primary">个人信用贷</h3>
                    </div>
                    <div class="p-6">
                        <div class="flex justify-between items-center mb-4">
                            <span class="text-gray-600">额度范围</span>
                            <span class="font-bold">1-50万</span>
                        </div>
                        <div class="flex justify-between items-center mb-4">
                            <span class="text-gray-600">年化利率</span>
                            <span class="font-bold text-secondary">3.88%-8.99%</span>
                        </div>
                        <div class="flex justify-between items-center mb-4">
                            <span class="text-gray-600">贷款期限</span>
                            <span class="font-bold">1-5年</span>
                        </div>
                        <div class="flex justify-between items-center mb-6">
                            <span class="text-gray-600">申请条件</span>
                            <span class="font-bold">信用良好</span>
                        </div>
                        <a href="#apply" class="block w-full text-center bg-primary hover:bg-primary/90 text-white font-bold py-2 px-4 rounded transition-all">
                            查看详情
                        </a>
                    </div>
                </div>
                
                <!-- 产品2 -->
                <div class="border rounded-lg overflow-hidden shadow-md card-hover">
                    <div class="bg-primary/10 p-4">
                        <h3 class="text-xl font-bold text-primary">房产抵押贷</h3>
                    </div>
                    <div class="p-6">
                        <div class="flex justify-between items-center mb-4">
                            <span class="text-gray-600">额度范围</span>
                            <span class="font-bold">10-1000万</span>
                        </div>
                        <div class="flex justify-between items-center mb-4">
                            <span class="text-gray-600">年化利率</span>
                            <span class="font-bold text-secondary">3.25%-6.88%</span>
                        </div>
                        <div class="flex justify-between items-center mb-4">
                            <span class="text-gray-600">贷款期限</span>
                            <span class="font-bold">1-30年</span>
                        </div>
                        <div class="flex justify-between items-center mb-6">
                            <span class="text-gray-600">申请条件</span>
                            <span class="font-bold">有房产</span>
                        </div>
                        <a href="#apply" class="block w-full text-center bg-primary hover:bg-primary/90 text-white font-bold py-2 px-4 rounded transition-all">
                            查看详情
                        </a>
                    </div>
                </div>
                
                <!-- 产品3 -->
                <div class="border rounded-lg overflow-hidden shadow-md card-hover">
                    <div class="bg-primary/10 p-4">
                        <h3 class="text-xl font-bold text-primary">企业经营贷</h3>
                    </div>
                    <div class="p-6">
                        <div class="flex justify-between items-center mb-4">
                            <span class="text-gray-600">额度范围</span>
                            <span class="font-bold">50-5000万</span>
                        </div>
                        <div class="flex justify-between items-center mb-4">
                            <span class="text-gray-600">年化利率</span>
                            <span class="font-bold text-secondary">3.68%-7.58%</span>
                        </div>
                        <div class="flex justify-between items-center mb-4">
                            <span class="text-gray-600">贷款期限</span>
                            <span class="font-bold">1-20年</span>
                        </div>
                        <div class="flex justify-between items-center mb-6">
                            <span class="text-gray-600">申请条件</span>
                            <span class="font-bold">企业经营良好</span>
                        </div>
                        <a href="#apply" class="block w-full text-center bg-primary hover:bg-primary/90 text-white font-bold py-2 px-4 rounded transition-all">
                            查看详情
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 申请流程 -->
    <section id="process" class="py-16 bg-neutral">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold text-center mb-12">贷款申请流程</h2>
            <div class="grid grid-cols-1 md:grid-cols-5 gap-4 max-w-5xl mx-auto">
                <!-- 步骤1 -->
                <div class="text-center">
                    <div class="w-16 h-16 rounded-full bg-primary text-white flex items-center justify-center text-xl font-bold mx-auto mb-4">1</div>
                    <h3 class="font-bold mb-2">在线咨询</h3>
                    <p class="text-gray-600 text-sm">填写基本信息，提交贷款需求</p>
                </div>
                
                <!-- 步骤2 -->
                <div class="text-center">
                    <div class="w-16 h-16 rounded-full bg-primary text-white flex items-center justify-center text-xl font-bold mx-auto mb-4">2</div>
                    <h3 class="font-bold mb-2">方案定制</h3>
                    <p class="text-gray-600 text-sm">专业顾问根据您的情况定制最优方案</p>
                </div>
                
                <!-- 步骤3 -->
                <div class="text-center">
                    <div class="w-16 h-16 rounded-full bg-primary text-white flex items-center justify-center text-xl font-bold mx-auto mb-4">3</div>
                    <h3 class="font-bold mb-2">材料提交</h3>
                    <p class="text-gray-600 text-sm">准备并提交相关申请材料</p>
                </div>
                
                <!-- 步骤4 -->
                <div class="text-center">
                    <div class="w-16 h-16 rounded-full bg-primary text-white flex items-center justify-center text-xl font-bold mx-auto mb-4">4</div>
                    <h3 class="font-bold mb-2">审核审批</h3>
                    <p class="text-gray-600 text-sm">银行审核，快速审批</p>
                </div>
                
                <!-- 步骤5 -->
                <div class="text-center">
                    <div class="w-16 h-16 rounded-full bg-primary text-white flex items-center justify-center text-xl font-bold mx-auto mb-4">5</div>
                    <h3 class="font-bold mb-2">放款到账</h3>
                    <p class="text-gray-600 text-sm">审批通过后，资金快速到账</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 申请表单 -->
    <section id="apply" class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <div class="max-w-4xl mx-auto bg-neutral rounded-xl p-8 shadow-md">
                <h2 class="text-2xl font-bold text-center mb-8">快速贷款申请</h2>
                <form id="loanForm" class="space-y-6">
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        <div>
                            <label for="name" class="block text-gray-700 mb-2">姓名</label>
                            <input type="text" id="name" name="name" required class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-primary">
                        </div>
                        <div>
                            <label for="phone" class="block text-gray-700 mb-2">手机号码</label>
                            <input type="tel" id="phone" name="phone" required pattern="^1[3-9]\d{9}$" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-primary">
                        </div>
                    </div>
                    
                    <div>
                        <label for="loanType" class="block text-gray-700 mb-2">贷款类型</label>
                        <select id="loanType" name="loanType" required class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-primary">
                            <option value="">请选择贷款类型</option>
                            <option value="credit">个人信用贷</option>
                            <option value="mortgage">房产抵押贷</option>
                            <option value="business">企业经营贷</option>
                            <option value="other">其他贷款</option>
                        </select>
                    </div>
                    
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        <div>
                            <label for="amount" class="block text-gray-700 mb-2">申请额度(万元)</label>
                            <input type="number" id="amount" name="amount" min="1" max="5000" required class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-primary">
                        </div>
                        <div>
                            <label for="term" class="block text-gray-700 mb-2">贷款期限(年)</label>
                            <input type="number" id="term" name="term" min="1" max="30" required class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-primary">
                        </div>
                    </div>
                    
                    <div>
                        <label for="desc" class="block text-gray-700 mb-2">贷款用途描述</label>
                        <textarea id="desc" name="desc" rows="3" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-primary"></textarea>
                    </div>
                    
                    <div class="flex items-center">
                        <input type="checkbox" id="agree" name="agree" required class="mr-2">
                        <label for="agree" class="text-gray-700 text-sm">我同意提供个人信息用于贷款咨询，且已阅读并同意<a href="#" class="text-primary">《隐私政策》</a></label>
                    </div>
                    
                    <button type="submit" class="w-full bg-secondary hover:bg-secondary/90 text-white font-bold py-3 px-6 rounded-lg transition-all">
                        提交申请 <i class="fa-solid fa-paper-plane ml-2"></i>
                    </button>
                </form>
            </div>
        </div>
    </section>

    <!-- 常见问题 -->
    <section id="faq" class="py-16 bg-neutral">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold text-center mb-12">常见问题解答</h2>
            <div class="max-w-3xl mx-auto space-y-4">
                <!-- 问题1 -->
                <div class="bg-white rounded-lg shadow-md overflow-hidden">
                    <button class="faq-btn w-full text-left px-6 py-4 flex justify-between items-center focus:outline-none">
                        <span class="font-bold">申请贷款需要哪些基本条件？</span>
                        <i class="fa-solid fa-chevron-down text-primary transition-transform"></i>
                    </button>
                    <div class="faq-content hidden px-6 py-4 bg-gray-50 border-t">
                        <p class="text-gray-700">
                            不同贷款产品的申请条件有所不同，基本条件包括：1. 年满18周岁，具有完全民事行为能力；2. 有稳定的收入来源；3. 个人信用记录良好；4. 提供真实有效的身份证明和收入证明。具体条件可根据您选择的贷款产品咨询我们的专业顾问。
                        </p>
                    </div>
                </div>
                
                <!-- 问题2 -->
                <div class="bg-white rounded-lg shadow-md overflow-hidden">
                    <button class="faq-btn w-full text-left px-6 py-4 flex justify-between items-center focus:outline-none">
                        <span class="font-bold">贷款审批需要多长时间？</span>
                        <i class="fa-solid fa-chevron-down text-primary transition-transform"></i>
                    </button>
                    <div class="faq-content hidden px-6 py-4 bg-gray-50 border-t">
                        <p class="text-gray-700">
                            审批时间因贷款类型而异：个人信用贷通常1-3个工作日，房产抵押贷7-15个工作日，企业经营贷7-20个工作日。我们会尽力加快审批流程，确保您的资金尽快到账。
                        </p>
                    </div>
                </div>
                
                <!-- 问题3 -->
                <div class="bg-white rounded-lg shadow-md overflow-hidden">
                    <button class="faq-btn w-full text-left px-6 py-4 flex justify-between items-center focus:outline-none">
                        <span class="font-bold">贷款利率是如何确定的？</span>
                        <i class="fa-solid fa-chevron-down text-primary transition-transform"></i>
                    </button>
                    <div class="faq-content hidden px-6 py-4 bg-gray-50 border-t">
                        <p class="text-gray-700">
                            贷款利率主要根据您的个人信用状况、还款能力、贷款金额、贷款期限以及市场利率水平综合确定。我们会对比多家银行的利率方案，为您选择最优惠的利率。
                        </p>
                    </div>
                </div>
                
                <!-- 问题4 -->
                <div class="bg-white rounded-lg shadow-md overflow-hidden">
                    <button class="faq-btn w-full text-left px-6 py-4 flex justify-between items-center focus:outline-none">
                        <span class="font-bold">申请贷款需要提供哪些材料？</span>
                        <i class="fa-solid fa-chevron-down text-primary transition-transform"></i>
                    </button>
                    <div class="faq-content hidden px-6 py-4 bg-gray-50 border-t">
                        <p class="text-gray-700">
                            基本材料包括：身份证、户口本、收入证明、银行流水等。房产抵押贷款还需提供房产证、土地证等；企业经营贷款需提供营业执照、财务报表等。具体材料清单我们会根据您的情况详细告知。
                        </p>
                    </div>
                </div>
                
                <!-- 问题5 -->
                <div class="bg-white rounded-lg shadow-md overflow-hidden">
                    <button class="faq-btn w-full text-left px-6 py-4 flex justify-between items-center focus:outline-none">
                        <span class="font-bold">如果信用记录不好，还能申请贷款吗？</span>
                        <i class="fa-solid fa-chevron-down text-primary transition-transform"></i>
                    </button>
                    <div class="faq-content hidden px-6 py-4 bg-gray-50 border-t">
                        <p class="text-gray-700">
                            信用记录不好并不代表完全无法申请贷款。我们有多种贷款方案可供选择，对于信用记录有瑕疵的客户，可通过提供抵押物、增加担保人、选择特定贷款产品等方式提高审批通过率。建议您联系我们的专业顾问，我们会根据您的具体情况制定最合适的方案。
                        </p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 联系我们 -->
    <section id="contact" class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold text-center mb-12">联系我们</h2>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8 max-w-5xl mx-auto">
                <!-- 电话咨询 -->
                <div class="bg-neutral p-6 rounded-lg text-center card-hover">
                    <i class="fa-solid fa-phone text-primary text-4xl mb-4"></i>
                    <h3 class="text-xl font-bold mb-2">电话咨询</h3>
                    <p class="text-gray-600 mb-4">7×24小时专业顾问为您解答</p>
                    <a href="tel:4008889999" class="text-primary font-bold text-lg">400-888-9999</a>
                </div>
                
                <!-- 在线咨询 -->
                <div class="bg-neutral p-6 rounded-lg text-center card-hover">
                    <i class="fa-solid fa-comments text-primary text-4xl mb-4"></i>
                    <h3 class="text-xl font-bold mb-2">在线咨询</h3>
                    <p class="text-gray-600 mb-4">扫码添加客服微信</p>
                    <div class="w-40 h-40 bg-white p-2 mx-auto">
                        <img src="https://picsum.photos/id/1/200/200" alt="客服微信" class="w-full h-full">
                    </div>
                </div>
                
                <!-- 公司地址 -->
                <div class="bg-neutral p-6 rounded-lg text-center card-hover">
                    <i class="fa-solid fa-map-marker-alt text-primary text-4xl mb-4"></i>
                    <h3 class="text-xl font-bold mb-2">公司地址</h3>
                    <p class="text-gray-600">北京市朝阳区建国路88号<br>金融中心A座15层</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 页脚 -->
    <footer class="bg-gray-900 text-white py-12">
        <div class="container mx-auto px-4">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-8">
                <div>
                    <div class="flex items-center space-x-2 mb-4">
                        <i class="fa-solid fa-hand-holding-dollar text-primary text-2xl"></i>
                        <span class="text-xl font-bold">安心助贷</span>
                    </div>
                    <p class="text-gray-400 mb-4">专业的助贷服务平台，<br>为您解决资金需求。</p>
                    <div class="flex space-x-4">
                        <a href="#" class="text-gray-400 hover:text-white"><i class="fa-brands fa-weixin text-xl"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white"><i class="fa-brands fa-weibo text-xl"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white"><i class="fa-brands fa-qq text-xl"></i></a>
                    </div>
                </div>
                
                <div>
                    <h4 class="text-lg font-bold mb-4">贷款产品</h4>
                    <ul class="space-y-2 text-gray-400">
                        <li><a href="#" class="hover:text-white">个人信用贷</a></li>
                        <li><a href="#" class="hover:text-white">房产抵押贷</a></li>
                        <li><a href="#" class="hover:text-white">企业经营贷</a></li>
                        <li><a href="#" class="hover:text-white">车辆抵押贷款</a></li>
                        <li><a href="#" class="hover:text-white">公积金贷款</a></li>
                    </ul>
                </div>
                
                <div>
                    <h4 class="text-lg font-bold mb-4">关于我们</h4>
                    <ul class="space-y-2 text-gray-400">
                        <li><a href="#" class="hover:text-white">公司简介</a></li>
                        <li><a href="#" class="hover:text-white">团队介绍</a></li>
                        <li><a href="#" class="hover:text-white">合作伙伴</a></li>
                        <li><a href="#" class="hover:text-white">新闻动态</a></li>
                        <li><a href="#" class="hover:text-white">招贤纳士</a></li>
                    </ul>
                </div>
                
                <div>
                    <h4 class="text-lg font-bold mb-4">法律信息</h4>
                    <ul class="space-y-2 text-gray-400">
                        <li><a href="#" class="hover:text-white">隐私政策</a></li>
                        <li><a href="#" class="hover:text-white">服务条款</a></li>
                        <li><a href="#" class="hover:text-white">风险提示</a></li>
                        <li><a href="#" class="hover:text-white">资质证书</a></li>
                        <li><a href="#" class="hover:text-white">投诉建议</a></li>
                    </ul>
                </div>
            </div>
            
            <div class="border-t border-gray-800 pt-8 text-center text-gray-500 text-sm">
                <p>© 2025 安心助贷 All Rights Reserved. 营业执照：XXXXXXXXXXXXXXX</p>
                <p class="mt-2">温馨提示：本平台仅提供贷款咨询服务，不提供放贷服务，所有贷款产品均由合作银行提供</p>
            </div>
        </div>
    </footer>

    <!-- JavaScript -->
    <script>
        // 移动端菜单切换
        document.getElementById('menuBtn').addEventListener('click', function() {
            const mobileMenu = document.getElementById('mobileMenu');
            mobileMenu.classList.toggle('hidden');
        });
        
        // FAQ折叠面板
        document.querySelectorAll('.faq-btn').forEach(btn => {
            btn.addEventListener('click', function() {
                const content = this.nextElementSibling;
                const icon = this.querySelector('i');
                
                // 切换当前面板
                content.classList.toggle('hidden');
                icon.classList.toggle('rotate-180');
                
                // 关闭其他面板
                document.querySelectorAll('.faq-btn').forEach(otherBtn => {
                    if (otherBtn !== btn) {
                        otherBtn.nextElementSibling.classList.add('hidden');
                        otherBtn.querySelector('i').classList.remove('rotate-180');
                    }
                });
            });
        });
        
        // 表单提交处理
        document.getElementById('loanForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            // 获取表单数据
            const formData = new FormData(this);
            const data = Object.fromEntries(formData.entries());
            
            // 模拟表单提交
            console.log('表单提交数据：', data);
            
            // 显示提交成功提示
            alert('您的贷款申请已提交成功，我们的专业顾问将在1个工作日内与您联系！');
            
            // 重置表单
            this.reset();
        });
        
        // 平滑滚动
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                const targetElement = document.querySelector(targetId);
                
                if (targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                    
                    // 关闭移动端菜单
                    document.getElementById('mobileMenu').classList.add('hidden');
                }
            });
        });
        
        // 导航栏滚动效果
        window.addEventListener('scroll', function() {
            const header = document.querySelector('header');
            if (window.scrollY > 50) {
                header.classList.add('py-2');
                header.classList.remove('py-3');
            } else {
                header.classList.add('py-3');
                header.classList.remove('py-2');
            }
        });
    </script>
</body>
</html>
