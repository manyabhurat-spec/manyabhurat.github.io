# manyabhurat.github.io
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Manya Bhurat | Portfolio</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;1,700&family=Inter:wght@300;400;600&display=swap');
        
        body { font-family: 'Inter', sans-serif; background-color: #fcfcfc; color: #1f2937; scroll-behavior: smooth; }
        .serif-title { font-family: 'Playfair Display', serif; font-style: italic; }
        
        /* Tab Transitions */
        .tab-content { display: none; animation: fadeIn 0.4s ease-out; }
        .tab-content.active { display: block; }
        
        /* Sub-Tab Transitions */
        .sub-content { display: none; }
        .sub-content.active { display: block; animation: fadeIn 0.3s ease-out; }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(8px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .nav-btn { position: relative; transition: color 0.2s; }
        .nav-btn.active { color: #2563eb; }
        .nav-btn.active::after {
            content: '';
            position: absolute;
            bottom: -18px;
            left: 0;
            width: 100%;
            height: 2px;
            background-color: #2563eb;
        }
        
        .card { background: white; border: 1px solid #f3f4f6; border-radius: 12px; transition: box-shadow 0.3s; }
        .card:hover { box-shadow: 0 4px 20px -10px rgba(0,0,0,0.1); }
        
        .sidebar-item { transition: all 0.2s; text-align: left; width: 100%; padding: 8px 12px; border-radius: 6px; font-size: 0.75rem; }
        .sidebar-item.active { background-color: #eff6ff; color: #2563eb; font-weight: 600; }
        .sidebar-item:not(.active):hover { background-color: #f9fafb; }
    </style>
</head>
<body>

    <nav class="bg-white border-b border-gray-100 sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-6 py-4 flex justify-between items-center">
            <div>
                <span class="font-bold text-lg block leading-tight">Manya Bhurat</span>
                <span class="text-[10px] text-gray-400 uppercase tracking-widest font-bold">Student</span>
            </div>
            <div class="flex space-x-8 text-sm font-medium text-gray-500">
                <button onclick="switchTab(event, 'about')" class="nav-btn active">About</button>
                <button onclick="switchTab(event, 'experience')" class="nav-btn">Experience</button>
                <button onclick="switchTab(event, 'education')" class="nav-btn">Education</button>
                <button onclick="switchTab(event, 'projects')" class="nav-btn">Projects</button>
                <button onclick="switchTab(event, 'skills')" class="nav-btn">Skills</button>
                <button onclick="switchTab(event, 'contact')" class="nav-btn">Contact</button>
            </div>
        </div>
    </nav>

    <main class="max-w-7xl mx-auto px-6 py-16">

        <section id="about" class="tab-content active">
            <div class="max-w-3xl">
                <span class="bg-blue-50 text-blue-600 px-3 py-1 rounded-full text-[10px] font-bold uppercase tracking-widest">Open to opportunities</span>
                <h1 class="text-7xl serif-title mt-6 mb-2">Manya Bhurat</h1>
                <p class="text-blue-500 text-2xl mb-8">Student</p>
                
                <div class="flex flex-wrap gap-6 text-sm text-gray-500 mb-12">
                    <span><i class="fa-solid fa-location-dot mr-2"></i>Bengaluru</span>
                    <a href="mailto:manya.bhurat@gmail.com" class="hover:text-blue-600"><i class="fa-solid fa-envelope mr-2"></i>manya.bhurat@gmail.com</a>
                    <a href="tel:+919900110832" class="hover:text-blue-600"><i class="fa-solid fa-phone mr-2"></i>+91 9900110832</a>
                </div>

                <h2 class="text-2xl font-bold serif-title mb-4">Professional Profile</h2>
                <p class="text-gray-600 leading-relaxed text-lg">
                    Motivated student with a foundation in video production and script development. Demonstrates creativity and adaptability through effective communication and collaboration, seeking opportunities to learn and grow within engaging projects. Committed to enhancing storytelling and visual marketing strategies through innovative content creation.
                </p>
            </div>
        </section>

        <section id="experience" class="tab-content">
            <span class="text-blue-500 font-bold text-[10px] uppercase tracking-[0.2em]">Career</span>
            <h2 class="text-4xl serif-title mt-2 mb-2">Work Experience</h2>
            <p class="text-gray-400 mb-12">A track record of building impactful products across startups and scale-ups.</p>
            
            <div class="grid md:grid-cols-[250px_1fr] gap-12">
                <div class="space-y-1">
                    <p class="text-[10px] font-bold text-gray-300 uppercase mb-4 px-3">Jump to Role</p>
                    <div class="sidebar-item active">Intern — WLDD</div>
                </div>
                <div class="card p-10">
                    <div class="flex justify-between items-start mb-8">
                        <div>
                            <h3 class="text-3xl serif-title">Intern</h3>
                            <p class="text-blue-600 font-semibold text-lg">WLDD</p>
                        </div>
                        <div class="text-right text-xs text-gray-400">
                            <p class="mb-1 uppercase font-bold tracking-tighter">April 2026 — May 2026</p>
                            <p><i class="fa-solid fa-location-dot mr-1"></i> Bengaluru</p>
                        </div>
                    </div>
                    <ul class="space-y-4 text-gray-600 leading-relaxed">
                        <li class="flex gap-3"><span>•</span> Produced and edited video content to enhance storytelling and audience engagement.</li>
                        <li class="flex gap-3"><span>•</span> Facilitated development of creative scripts for promotional and digital content to enhance audience engagement.</li>
                        <li class="flex gap-3"><span>•</span> Executed planning and production of video shoots for e-commerce company Meesho to enhance visual marketing strategies.</li>
                        <li class="flex gap-3"><span>•</span> Communicate concepts and product narratives effectively through selected video segments.</li>
                    </ul>
                </div>
            </div>
        </section>

        <section id="education" class="tab-content">
            <span class="text-blue-500 font-bold text-[10px] uppercase tracking-[0.2em]">Academic</span>
            <h2 class="text-4xl serif-title mt-2 mb-2">Education</h2>
            <p class="text-gray-400 mb-12">Academic foundations that shaped my approach to engineering and problem-solving.</p>
            
            <div class="card p-10 flex justify-between items-start max-w-4xl">
                <div>
                    <h3 class="text-2xl serif-title italic">Student - Grade 9</h3>
                    <p class="text-blue-600 font-semibold mt-1">National Academy For Learning</p>
                    <p class="text-gray-400 text-sm mt-1"><i class="fa-solid fa-location-dot mr-1"></i> Bengaluru</p>
                    
                    <div class="mt-10 bg-gray-50 rounded-xl p-6 w-[400px]">
                        <p class="text-[10px] font-bold text-gray-400 uppercase tracking-widest">Achievements</p>
                        <div class="h-12 flex items-center text-gray-300 italic text-sm italic">Academic excellence and creative contributions...</div>
                    </div>
                </div>
                <div class="border border-blue-100 bg-blue-50 text-blue-600 px-5 py-1.5 rounded-full text-xs font-bold">2014 — 2029</div>
            </div>
        </section>

        <section id="projects" class="tab-content">
            <span class="text-blue-500 font-bold text-[10px] uppercase tracking-[0.2em]">Open Source</span>
            <h2 class="text-4xl serif-title mt-2 mb-2">Projects</h2>
            <p class="text-gray-400 mb-12">Open-source tools and side projects I've built and maintained.</p>

            <div class="grid md:grid-cols-[250px_1fr] gap-12">
                <div class="card p-4 space-y-1 h-fit">
                    <p class="text-[10px] font-bold text-gray-300 uppercase mb-4 px-3">Select Project</p>
                    <button onclick="switchSubTab(event, 'projects', 'p1')" class="sidebar-item active">Helping Hand</button>
                    <button onclick="switchSubTab(event, 'projects', 'p2')" class="sidebar-item">Indoor Navigator for Malls</button>
                    <button onclick="switchSubTab(event, 'projects', 'p3')" class="sidebar-item">Game Development</button>
                    <button onclick="switchSubTab(event, 'projects', 'p4')" class="sidebar-item">Hardware projects</button>
                </div>

                <div class="card p-10 min-h-[400px]">
                    <div id="p1" class="sub-content active">
                        <h3 class="text-3xl serif-title mb-6">Helping Hand</h3>
                        <p class="text-gray-600 mb-6 leading-relaxed">Helping Hand, provides local vendors in our neighborhood get exposure so that people like us can buy products from them instead of ordering online.</p>
                        <p class="text-gray-600 mb-8 leading-relaxed">Helping Hand serves as a vital community-driven platform dedicated to empowering local vendors and small neighborhood businesses by enhancing their visibility and connectivity with local consumers.</p>
                        <div class="bg-blue-50 p-6 rounded-xl border-l-4 border-blue-500">
                            <p class="text-[10px] font-bold text-blue-400 uppercase mb-2">Highlights</p>
                            <p class="text-gray-700 font-medium italic">"Helping Hand strengthens our community by giving local vendors the exposure they need, fostering a sustainable local economy."</p>
                        </div>
                    </div>

                    <div id="p2" class="sub-content">
                        <h3 class="text-3xl serif-title mb-6">Indoor Navigator for Malls</h3>
                        <p class="text-gray-600 mb-6 leading-relaxed">A smart application designed to make navigating large indoor spaces like shopping malls quick and stress-free.</p>
                        <p class="text-gray-600">Provides real-time directions inside malls, saving time and eliminating confusion for shoppers.</p>
                    </div>

                    <div id="p3" class="sub-content">
                        <h3 class="text-3xl serif-title mb-6">Game Development</h3>
                        <p class="text-gray-600 mb-6 leading-relaxed">Created interactive games such as Snake & Ladder and Whack-a-Mole using logic-based programming.</p>
                        <p class="text-gray-600">Focused on building engaging user interfaces and seamless game logic for better user retention.</p>
                    </div>

                    <div id="p4" class="sub-content">
                        <h3 class="text-3xl serif-title mb-6">Hardware projects</h3>
                        <p class="text-gray-600 mb-6 leading-relaxed">Built a guitar-like instrument where wired strings trigger sounds using logic and circuit connections.</p>
                        <p class="text-gray-600 italic text-sm">Hardware used: Micro:bit and physical electronic components.</p>
                    </div>
                </div>
            </div>
        </section>

        <section id="skills" class="tab-content">
            <span class="text-blue-500 font-bold text-[10px] uppercase tracking-[0.2em]">Technical & Professional</span>
            <h2 class="text-4xl serif-title mt-2 mb-2">Skills</h2>
            <p class="text-gray-400 mb-12">Technologies, tools, and practices I use to build reliable, scalable software.</p>

            <div class="grid md:grid-cols-[250px_1fr] gap-12">
                <div class="card p-4 space-y-1 h-fit">
                    <p class="text-[10px] font-bold text-gray-300 uppercase mb-4 px-3">Categories</p>
                    <button onclick="switchSubTab(event, 'skills', 's1')" class="sidebar-item active">Coding Languages</button>
                    <button onclick="switchSubTab(event, 'skills', 's2')" class="sidebar-item">Languages</button>
                    <button onclick="switchSubTab(event, 'skills', 's3')" class="sidebar-item">Finance</button>
                </div>

                <div class="card p-10">
                    <div id="s1" class="sub-content active">
                        <h3 class="text-2xl serif-title italic mb-8">Coding Languages</h3>
                        <div class="flex flex-wrap gap-4">
                            <div class="border rounded-full px-5 py-2.5 text-sm flex items-center">
                                Block Coding <span class="bg-orange-50 text-orange-600 px-2 py-0.5 rounded text-[10px] font-bold ml-3">ADVANCED</span>
                            </div>
                            <div class="border rounded-full px-5 py-2.5 text-sm flex items-center">
                                Python <span class="bg-blue-50 text-blue-600 px-2 py-0.5 rounded text-[10px] font-bold ml-3">INTERMEDIATE</span>
                            </div>
                            <div class="border rounded-full px-5 py-2.5 text-sm flex items-center">
                                HTML <span class="bg-blue-50 text-blue-600 px-2 py-0.5 rounded text-[10px] font-bold ml-3">INTERMEDIATE</span>
                            </div>
                            <div class="border rounded-full px-5 py-2.5 text-sm flex items-center text-gray-400">
                                JavaScript <span class="bg-gray-50 text-gray-400 px-2 py-0.5 rounded text-[10px] font-bold ml-3 uppercase">Familiar</span>
                            </div>
                        </div>
                    </div>

                    <div id="s2" class="sub-content">
                        <h3 class="text-2xl serif-title italic mb-8">Languages</h3>
                        <div class="flex flex-wrap gap-4">
                            <div class="border rounded-full px-5 py-2.5 text-sm flex items-center">
                                English <span class="bg-orange-50 text-orange-600 px-2 py-0.5 rounded text-[10px] font-bold ml-3 uppercase">Advanced</span>
                            </div>
                            <div class="border rounded-full px-5 py-2.5 text-sm flex items-center">
                                French <span class="bg-blue-50 text-blue-600 px-2 py-0.5 rounded text-[10px] font-bold ml-3 uppercase">Intermediate</span>
                            </div>
                            <div class="border rounded-full px-5 py-2.5 text-sm flex items-center">
                                Hindi <span class="bg-blue-50 text-blue-600 px-2 py-0.5 rounded text-[10px] font-bold ml-3 uppercase">Intermediate</span>
                            </div>
                        </div>
                    </div>

                    <div id="s3" class="sub-content">
                        <h3 class="text-2xl serif-title italic mb-6">Financial Literacy</h3>
                        <div class="bg-blue-50 p-6 rounded-xl border-l-4 border-blue-500">
                            <p class="text-gray-700 leading-relaxed">
                                I possess a strong interest and growing foundation in financial principles, including personal budgeting, investment basics, and understanding market trends. My approach focuses on applying analytical thinking to financial decision-making and exploring the intersection of technology and modern finance to better understand economic ecosystems.
                            </p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section id="contact" class="tab-content">
            <span class="text-blue-500 font-bold text-[10px] uppercase tracking-[0.2em]">Contact</span>
            <h2 class="text-4xl serif-title mt-2 mb-2">Get in Touch</h2>
            <p class="text-gray-400 mb-12">I'm always open to interesting conversations, collaboration, and new opportunities.</p>

            <div class="max-w-4xl mx-auto text-center py-12">
                <div class="card p-12 bg-white shadow-sm border border-gray-100">
                    <h3 class="text-3xl serif-title italic mb-6 text-blue-600">Let's Connect</h3>
                    <p class="text-gray-600 text-lg mb-10 leading-relaxed">
                        To get in touch, please contact <a href="mailto:manya.bhurat@gmail.com" class="font-bold text-blue-600 hover:underline">manya.bhurat@gmail.com</a> <br> 
                        or message her on WhatsApp.
                    </p>
                    
                    <div class="flex flex-col md:flex-row justify-center gap-6">
                        <a href="mailto:manya.bhurat@gmail.com" class="bg-blue-600 text-white px-8 py-4 rounded-full font-bold hover:bg-blue-700 transition flex items-center justify-center gap-3">
                            <i class="fa-solid fa-envelope"></i> Send an Email
                        </a>
                        <a href="https://wa.me/919900110832" target="_blank" class="bg-green-500 text-white px-8 py-4 rounded-full font-bold hover:bg-green-600 transition flex items-center justify-center gap-3">
                            <i class="fa-brands fa-whatsapp"></i> Message on WhatsApp
                        </a>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <footer class="text-center py-20 text-gray-300 text-xs tracking-widest">
        &copy; 2026 MANYA BHURAT. BUILT WITH CARE.
    </footer>

    <script>
        // Global Tab Switching Logic
        function switchTab(evt, tabId) {
            const tabs = document.querySelectorAll('.tab-content');
            tabs.forEach(tab => tab.classList.remove('active'));

            const navBtns = document.querySelectorAll('.nav-btn');
            navBtns.forEach(btn => btn.classList.remove('active'));

            document.getElementById(tabId).classList.add('active');
            evt.currentTarget.classList.add('active');
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // Section-Specific Sidebar Switching Logic
        function switchSubTab(evt, sectionId, contentId) {
            const section = document.getElementById(sectionId);
            
            // 1. Hide all text blocks in this section
            const contents = section.querySelectorAll('.sub-content');
            contents.forEach(c => c.classList.remove('active'));
            
            // 2. Remove active state from all sidebar buttons in this section
            const btns = section.querySelectorAll('.sidebar-item');
            btns.forEach(b => b.classList.remove('active'));
            
            // 3. Show selected text and set button to active
            document.getElementById(contentId).classList.add('active');
            evt.currentTarget.classList.add('active');
        }
    </script>
</body>
</html>
