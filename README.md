/*
Single-file React component: LandingPage
- Save as: LandingPage.react.jsx (or .tsx if you prefer TypeScript)
- Preview: This uses Tailwind CSS and shadcn/ui components (optional). To run locally:
  1. Create a Vite/Next.js app with Tailwind configured.
  2. Install recommended packages (if you want shadcn and icons):
     npm install lucide-react framer-motion
  3. Place this file in your components/pages folder and import it into your app.

This file is intentionally self-contained and styled with Tailwind classes. Edit text, colors, or sections as you like.
*/

import React from "react";
import { Mail, Phone, CheckCircle } from "lucide-react";
import { motion } from "framer-motion";

export default function LandingPage() {
  return (
    <div className="min-h-screen bg-gradient-to-b from-white via-slate-50 to-slate-100 text-slate-900">
      {/* NAV */}
      <header className="max-w-6xl mx-auto px-6 py-6 flex items-center justify-between">
        <div className="flex items-center gap-3">
          <div className="w-10 h-10 rounded-2xl bg-gradient-to-br from-indigo-500 to-teal-400 flex items-center justify-center text-white font-bold">A</div>
          <div>
            <h1 className="font-semibold text-lg">AmritoStudio</h1>
            <p className="text-xs text-slate-500">Design • Web • Product</p>
          </div>
        </div>
        <nav className="hidden md:flex gap-6 text-sm text-slate-600">
          <a className="hover:text-slate-900" href="#features">Features</a>
          <a className="hover:text-slate-900" href="#services">Services</a>
          <a className="hover:text-slate-900" href="#pricing">Pricing</a>
          <a className="hover:text-slate-900" href="#contact">Contact</a>
        </nav>
        <div className="hidden md:block">
          <button className="px-4 py-2 rounded-full bg-indigo-600 text-white text-sm shadow">Get started</button>
        </div>
      </header>

      {/* HERO */}
      <main className="max-w-6xl mx-auto px-6">
        <section className="grid grid-cols-1 md:grid-cols-2 gap-8 items-center py-12">
          <div>
            <motion.h2
              initial={{ opacity: 0, y: 12 }}
              animate={{ opacity: 1, y: 0 }}
              transition={{ delay: 0.05 }}
              className="text-4xl md:text-5xl font-extrabold leading-tight">
              Launch a beautiful website — fast.
            </motion.h2>
            <p className="mt-4 text-slate-600 max-w-xl">
              I build fast, accessible websites with clean design and thoughtful UX. Responsive layouts, content editing, and conversion-focused pages included.
            </p>

            <div className="mt-6 flex gap-3">
              <a href="#contact" className="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-indigo-600 text-white">Contact me</a>
              <a href="#services" className="inline-flex items-center gap-2 px-4 py-2 rounded-full border border-slate-200 text-slate-700">See services</a>
            </div>

            <div className="mt-6 grid grid-cols-3 gap-3 text-sm text-slate-600">
              <div className="flex items-start gap-2">
                <CheckCircle className="w-5 h-5 text-emerald-500" />
                <div>
                  <div className="font-medium">Fast delivery</div>
                  <div className="text-xs">Initial draft in 3–5 business days</div>
                </div>
              </div>
              <div className="flex items-start gap-2">
                <CheckCircle className="w-5 h-5 text-emerald-500" />
                <div>
                  <div className="font-medium">Responsive</div>
                  <div className="text-xs">Looks great on mobile & desktop</div>
                </div>
              </div>
              <div className="flex items-start gap-2">
                <CheckCircle className="w-5 h-5 text-emerald-500" />
                <div>
                  <div className="font-medium">SEO-ready</div>
                  <div className="text-xs">Semantic markup and performance-minded</div>
                </div>
              </div>
