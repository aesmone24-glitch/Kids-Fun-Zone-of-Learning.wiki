Welcome to the Kids-Fun-Zone-of-Learning wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kids Fun Zone | Learn & Play</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Fredoka+One&family=Quicksand:wght@500;700&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Quicksand', sans-serif; }
        h1, h2 { font-family: 'Fredoka One', cursive; }
        .blob-shape { border-radius: 42% 58% 70% 30% / 45% 45% 55% 55%; }
        .video-card:hover { transform: scale(1.05) rotate(2deg); }
    </style>
</head>
<body class="bg-yellow-50 text-gray-800">

    <header class="relative overflow-hidden bg-sky-400 text-white pb-20 pt-10 px-6 text-center">
        <div class="absolute top-0 left-0 w-24 h-24 bg-white/20 rounded-full -translate-x-10 -translate-y-10"></div>
        <div class="absolute bottom-0 right-0 w-32 h-32 bg-yellow-300/30 blob-shape translate-x-10 translate-y-10"></div>
        
        <nav class="flex justify-between items-center max-w-6xl mx-auto mb-12">
            <div class="text-3xl font-bold tracking-wider">🚀 KIDS FUN ZONE</div>
            <div class="hidden md:flex gap-6 text-lg font-bold">
                <a href="#" class="hover:text-yellow-200 transition">Videos</a>
                <a href="#" class="hover:text-yellow-200 transition">Games</a>
                <a href="#" class="hover:text-yellow-200 transition">Art</a>
            </div>
        </nav>

        <h1 class="text-5xl md:text-7xl mb-4 drop-shadow-lg">Let's Explore & Learn!</h1>
        <p class="text-xl md:text-2xl opacity-90 max-w-2xl mx-auto">Click on a video below to start your magical adventure today.</p>
    </header>

    <main class="max-w-6xl mx-auto px-6 -mt-12">
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">
            
            <div class="video-card bg-white rounded-3xl shadow-xl overflow-hidden transition-all duration-300 border-8 border-pink-400">
                <div class="relative pt-[56.25%] bg-gray-200">
                    <iframe class="absolute inset-0 w-full h-full" src="https://www.youtube.com/embed/HQm-67F7dF8" title="ABC Song" frameborder="0" allowfullscreen></iframe>
                </div>
                <div class="p-6 text-center">
                    <h3 class="text-2xl font-bold text-pink-500 mb-2">Alphabet Adventure</h3>
                    <p class="text-gray-600 italic">Sing along and learn your ABCs!</p>
                </div>
            </div>

            <div class="video-card bg-white rounded-3xl shadow-xl overflow-hidden transition-all duration-300 border-8 border-green-400">
                <div class="relative pt-[56.25%] bg-gray-200">
                    <iframe class="absolute inset-0 w-full h-full" src="https://www.youtube.com/embed/pWepfJ-8XU0" title="Numbers Song" frameborder="0" allowfullscreen></iframe>
                </div>
                <div class="p-6 text-center">
                    <h3 class="text-2xl font-bold text-green-500 mb-2">Counting Space</h3>
                    <p class="text-gray-600 italic">Count to 10 with the friendly aliens.</p>
                </div>
            </div>

            <div class="video-card bg-white rounded-3xl shadow-xl overflow-hidden transition-all duration-300 border-8 border-purple-400">
                <div class="relative pt-[56.25%] bg-gray-200">
                    <iframe class="absolute inset-0 w-full h-full" src="https://www.youtube.com/embed/fN1Cyr0ZK9M" title="Color Song" frameborder="0" allowfullscreen></iframe>
                </div>
                <div class="p-6 text-center">
                    <h3 class="text-2xl font-bold text-purple-500 mb-2">Color Magic</h3>
                    <p class="text-gray-600 italic">Paint the world with beautiful colors.</p>
                </div>
            </div>