# Promptly
import { Link, useLocation } from "wouter";
import { LayoutGrid, Plus, Heart, Settings, Library, Sparkles, LogOut } from "lucide-react";
import { cn } from "@/lib/utils";
import { useAuth } from "@/hooks/use-auth";

const NAV_ITEMS = [
  { icon: LayoutGrid, label: "All Prompts", href: "/" },
  { icon: Heart, label: "Favorites", href: "/favorites" },
  { icon: Sparkles, label: "AI Generator", href: "/create?mode=ai" },
];

export function Sidebar() {
  const [location] = useLocation();
  const { user, logout } = useAuth();
  const isOwner = user?.email === import.meta.env.VITE_OWNER_EMAIL;

  return (
    <aside className="w-64 h-screen border-r border-white/10 bg-black fixed left-0 top-0 hidden md:flex flex-col z-20 text-white">
      <div className="p-6">
        <div className="flex items-center gap-3 mb-8">
          <div className="w-8 h-8 rounded-lg bg-white flex items-center justify-center text-black font-bold font-display shadow-lg shadow-white/10">
            G
          </div>
          <h1 className="font-display font-bold text-xl tracking-tight text-white">Gen-GPT</h1>
        </div>

        {isOwner && (
          <Link href="/create" className="w-full">
            <button className="w-full mb-8 py-3 px-4 rounded-lg bg-white text-black font-bold shadow-lg shadow-white/5 hover:bg-gray-100 hover:-translate-y-0.5 active:translate-y-0 transition-all duration-200 flex items-center justify-center gap-2">
              <Plus className="w-5 h-5" />
              Create New
            </button>
          </Link>
        )}

        <nav className="space-y-1">
          {NAV_ITEMS.map((item) => {
            const isActive = location === item.href;
