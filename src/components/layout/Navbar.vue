<template>
    <div>
        <nav class="bg-white shadow-lg sticky top-0 z-50">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex justify-between h-16">
                    <!-- Left Section - Logo/Brand -->
                    <div class="flex items-center">
                        <a href="#" class="flex items-center group">
                            <div
                                class="bg-blue-600 group-hover:bg-blue-700 p-2 rounded-lg transition-colors duration-300">
                                <i class="fas fa-cube text-white text-xl"></i>
                            </div>
                            <span
                                class="ml-3 text-xl font-bold text-gray-800 group-hover:text-blue-600 transition-colors duration-300">AcmePro</span>
                        </a>
                    </div>

                    <!-- Center Section - Main Navigation (Desktop) -->
                    <div class="hidden md:flex items-center space-x-1">
                        <div class="dropdown relative">
                            <button
                                class="nav-link text-gray-700 hover:text-blue-600 px-4 py-2 flex items-center rounded-lg hover:bg-blue-50 transition-colors duration-200">
                                <i class="fas fa-home mr-2"></i>
                                Home
                            </button>
                        </div>

                        <div class="dropdown relative">
                            <button
                                class="nav-link text-gray-700 hover:text-blue-600 px-4 py-2 flex items-center rounded-lg hover:bg-blue-50 transition-colors duration-200">
                                <i class="fas fa-briefcase mr-2"></i>
                                Shop
                                <i class="fas fa-chevron-down ml-1 text-xs transition-transform duration-200"></i>
                            </button>
                        </div>

                        <a href="#"
                            class="nav-link text-gray-700 hover:text-blue-600 px-4 py-2 flex items-center rounded-lg hover:bg-blue-50 transition-colors duration-200">
                            <i class="fas fa-building mr-2"></i>
                            Categories
                        </a>

                        <div class="dropdown relative">
                            <button
                                class="nav-link text-gray-700 hover:text-blue-600 px-4 py-2 flex items-center rounded-lg hover:bg-blue-50 transition-colors duration-200">
                                <i class="fas fa-file-alt mr-2"></i>
                                Contact
                                <i class="fas fa-chevron-down ml-1 text-xs transition-transform duration-200"></i>
                            </button>

                        </div>

                        <a href="#"
                            class="nav-link text-gray-700 hover:text-blue-600 px-4 py-2 flex items-center rounded-lg hover:bg-blue-50 transition-colors duration-200">
                            <i class="fas fa-envelope mr-2"></i>
                            About
                        </a>
                        <form action="/search" class="max-w-120 w-full px-4 ">
                            <div class="relative">
                                <input type="text" name="q"
                                    class="w-full border border-gray-50 h-6 shadow p-4 rounded-full "
                                    placeholder="search">
                                <button type="submit">
                                    <svg class="text-teal-400 h-4 w-4 absolute top-2.5 right-3 fill-current dark:text-teal-300"
                                        xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink"
                                        version="1.1" x="0px" y="0px" viewBox="0 0 56.966 56.966"
                                        style="enable-background:new 0 0 56.966 56.966;" xml:space="preserve">
                                        <path
                                            d="M55.146,51.887L41.588,37.786c3.486-4.144,5.396-9.358,5.396-14.786c0-12.682-10.318-23-23-23s-23,10.318-23,23  s10.318,23,23,23c4.761,0,9.298-1.436,13.177-4.162l13.661,14.208c0.571,0.593,1.339,0.92,2.162,0.92  c0.779,0,1.518-0.297,2.079-0.837C56.255,54.982,56.293,53.08,55.146,51.887z M23.984,6c9.374,0,17,7.626,17,17s-7.626,17-17,17  s-17-7.626-17-17S14.61,6,23.984,6z">
                                        </path>
                                    </svg>
                                </button>
                            </div>
                        </form>
                    </div>

                    <!-- Right Section - Actions -->
                    <div class="flex items-center space-x-3">
                        <button
                            class="p-2 text-gray-600 hover:text-blue-600 rounded-full hover:bg-gray-100 transition-colors duration-200 relative">
                            <i class="fas fa-search"></i>
                            <span class="sr-only">Search</span>
                        </button>

                        <button
                            class="p-2 text-gray-600 hover:text-blue-600 rounded-full hover:bg-gray-100 transition-colors duration-200 relative">
                            <i class="fas fa-bell"></i>
                            <span class="sr-only">Notifications</span>
                            <span
                                class="absolute top-0 right-0 h-2.5 w-2.5 rounded-full bg-red-500 border-2 border-white"></span>
                        </button>

                        <div class="hidden md: h-6 w-px bg-gray-200"></div>

                        <div class="dropdown relative">
                            <button class="flex items-center space-x-2 focus:outline-none group">
                                <div class="relative">
                                    <div
                                        class="h-9 w-9 rounded-full bg-blue-100 flex items-center justify-center text-blue-600 overflow-hidden avatar-ring">
                                        <img src="https://randomuser.me/api/portraits/men/32.jpg" alt="User"
                                            class="h-full w-full object-cover">
                                    </div>
                                    <span
                                        class="absolute bottom-0 right-0  h-2.5 w-2.5 rounded-full bg-green-500 border-2 border-white"></span>
                                </div>
                                <div class="hidden lg:flex flex-col items-start">
                                    <span
                                        class="text-sm font-medium text-gray-700 group-hover:text-blue-600 transition-colors duration-200">John
                                        Doe</span>
                                    <span class="text-xs text-gray-500">Admin</span>
                                </div>
                                <i
                                    class="fas fa-chevron-down text-xs text-gray-500 hidden lg:inline transition-transform duration-200 group-hover:text-blue-600"></i>
                            </button>
                            <div
                                class="dropdown-menu absolute right-0 mt-2 w-64 bg-white rounded-lg shadow-xl py-1 z-50 opacity-0 invisible transition-all duration-300 transform -translate-y-2 border border-gray-100">
                                <div class="px-4 py-3 border-b border-gray-100">
                                    <div class="flex items-center">
                                        <div
                                            class="h-10 w-10 rounded-full bg-blue-100 flex items-center justify-center text-blue-600 overflow-hidden mr-3">
                                            <img src="https://randomuser.me/api/portraits/men/32.jpg" alt="User"
                                                class="h-full w-full object-cover">
                                        </div>
                                        <div>
                                            <p class="font-medium text-gray-900">John Doe</p>
                                            <p class="text-sm text-gray-500">john@example.com</p>
                                        </div>
                                    </div>
                                </div>
                                <a href="#"
                                    class=" px-4 py-2.5 text-gray-700 hover:bg-blue-50 hover:text-blue-600 flex items-center transition-colors duration-200">
                                    <i class="fas fa-user-circle text-gray-400 mr-3 w-5 text-center"></i>
                                    My Profile
                                </a>
                                <a href="#"
                                    class=" px-4 py-2.5 text-gray-700 hover:bg-blue-50 hover:text-blue-600 flex items-center transition-colors duration-200">
                                    <i class="fas fa-cog text-gray-400 mr-3 w-5 text-center"></i>
                                    Account Settings
                                </a>
                                <a href="#"
                                    class=" px-4 py-2.5 text-gray-700 hover:bg-blue-50 hover:text-blue-600 flex items-center transition-colors duration-200">
                                    <i class="fas fa-envelope text-gray-400 mr-3 w-5 text-center"></i>
                                    Messages
                                    <span
                                        class="ml-auto bg-blue-600 text-white text-xs font-bold px-2 py-0.5 rounded-full">3</span>
                                </a>
                                <div class="border-t border-gray-100 my-1"></div>
                                <a href="#"
                                    class=" px-4 py-2.5 text-gray-700 hover:bg-blue-50 hover:text-blue-600 flex items-center transition-colors duration-200">
                                    <i class="fas fa-sign-out-alt text-gray-400 mr-3 w-5 text-center"></i>
                                    Sign out
                                </a>
                            </div>
                        </div>

                        <button id="mobile-menu-button"
                            class="md:hidden p-2 text-gray-600 hover:text-blue-600 rounded-lg hover:bg-gray-100 transition-colors duration-200">
                            <i class="fas fa-bars text-xl"></i>
                            <span class="sr-only">Menu</span>
                        </button>
                    </div>
                </div>
            </div>

            <!-- Mobile Menu -->
            <div id="mobile-menu" class="mobile-menu md:hidden bg-white border-t border-gray-200">
                <div class="px-2 pt-2 pb-4 space-y-1">
                    <a href="#"
                        class=" px-4 py-3 rounded-lg text-base font-medium text-gray-700 hover:text-blue-600 hover:bg-blue-50 flex items-center transition-colors duration-200">
                        <i class="fas fa-home text-blue-500 mr-3 w-5 text-center"></i>
                        Home
                    </a>
                    <div class="group">
                        <button
                            class="w-full flex justify-between items-center px-4 py-3 rounded-lg text-base font-medium text-gray-700 hover:text-blue-600 hover:bg-blue-50 transition-colors duration-200">
                            <div class="flex items-center">
                                <i class="fas fa-briefcase text-blue-500 mr-3 w-5 text-center"></i>
                                Shop
                            </div>
                            <i
                                class="fas fa-chevron-down text-xs transition-transform duration-200 group-focus:rotate-180"></i>
                        </button>
                    </div>
                    <a href="#"
                        class=" px-4 py-3 rounded-lg text-base font-medium text-gray-700 hover:text-blue-600 hover:bg-blue-50 flex items-center transition-colors duration-200">
                        <i class="fas fa-building text-blue-500 mr-3 w-5 text-center"></i>
                        Categories
                    </a>
                    <a href="#"
                        class=" px-4 py-3 rounded-lg text-base font-medium text-gray-700 hover:text-blue-600 hover:bg-blue-50 flex items-center transition-colors duration-200">
                        <i class="fas fa-envelope text-blue-500 mr-3 w-5 text-center"></i>
                        Contact
                    </a>
                    <a href="#"
                        class=" px-4 py-3 rounded-lg text-base font-medium text-gray-700 hover:text-blue-600 hover:bg-blue-50 flex items-center transition-colors duration-200">
                        <i class="fas fa-envelope text-blue-500 mr-3 w-5 text-center"></i>
                        About
                    </a>
                    <div class="border-t border-gray-200 pt-2 mt-2">
                        <a href="#"
                            class=" px-4 py-3 rounded-lg text-base font-medium text-gray-700 hover:text-blue-600 hover:bg-blue-50 flex items-center transition-colors duration-200">
                            <i class="fas fa-user-circle text-blue-500 mr-3 w-5 text-center"></i>
                            Profile
                        </a>
                        <a href="#"
                            class=" px-4 py-3 rounded-lg text-base font-medium text-gray-700 hover:text-blue-600 hover:bg-blue-50 flex items-center transition-colors duration-200">
                            <i class="fas fa-cog text-blue-500 mr-3 w-5 text-center"></i>
                            Settings
                        </a>
                        <a href="#"
                            class=" px-4 py-3 rounded-lg text-base font-medium text-gray-700 hover:text-blue-600 hover:bg-blue-50 flex items-center transition-colors duration-200">
                            <i class="fas fa-sign-out-alt text-blue-500 mr-3 w-5 text-center"></i>
                            Sign Out
                        </a>
                    </div>
                </div>
            </div>
        </nav>
    </div>
</template>

<script>

</script>
