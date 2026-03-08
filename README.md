import React, { useState, useEffect } from 'react';
import { initializeApp } from 'firebase/app';
import { getAuth, signInAnonymously, onAuthStateChanged, signInWithCustomToken } from 'firebase/auth';
import { getFirestore, doc, setDoc, updateDoc, onSnapshot, addDoc, collection } from 'firebase/firestore';
import { 
  Gift, Play, List, Share2, MousePointer2, Youtube, 
  CheckCircle, Coins, User, Home, RotateCw, Trophy,
  Wallet, X, Lock, ShieldCheck, Bell, MonitorPlay, Timer,
  Key
} from 'lucide-react';

// Firebase Configuration
const firebaseConfig = JSON.parse(__firebase_config);
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'reward-pro-app';

export default function App() {
  const [user, setUser] = useState(null);
  const [userData, setUserData] = useState({ points: 0, history: [] });
  const [activeTab, setActiveTab] = useState('home');
  const [loading, setLoading] = useState(true);
  const [message, setMessage] = useState('');
  const [isAdLoading, setIsAdLoading] = useState(false);
  const [showAdminStatus, setShowAdminStatus] = useState(false);

  useEffect(() => {
    const initAuth = async () => {
      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (error) { console.error(error); }
    };
    initAuth();
    const unsubscribe = onAuthStateChanged(auth, (currentUser) => {
      setUser(currentUser);
      if (!currentUser) setLoading(false);
    });
    return () => unsubscribe();
  }, []);

  useEffect(() => {
    if (!user) return;
    const userDocRef = doc(db, 'artifacts', appId, 'users', user.uid, 'profile', 'data');
    const unsubscribe = onSnapshot(userDocRef, (docSnap) => {
      if (docSnap.exists()) {
        setUserData(docSnap.data());
      } else {
        const initialData = { points: 0, history: [], uid: user.uid, name: "User" };
        setDoc(userDocRef, initialData);
        setUserData(initialData);
      }
      setLoading(false);
    }, () => setLoading(false));
    return () => unsubscribe();
  }, [user]);

  const showToast = (msg) => {
    setMessage(msg);
    setTimeout(() => setMessage(''), 3000);
  };

  // This function sends the reward code directly to the Admin
  const handleWatchAdAndSendToAdmin = async () => {
    setIsAdLoading(true);
    
    // Ad duration simulation (5 seconds)
    setTimeout(async () => {
      try {
        // Generating a random redeem code for the admin
        const secretRedeemCode = "GPLAY-" + Math.random().toString(36).substring(2, 10).toUpperCase();
        
        // Storing reward in "admin_rewards" collection
        const adminRewardRef = collection(db, 'artifacts', appId, 'public', 'data', 'admin_rewards');
        await addDoc(adminRewardRef, {
          generatedCode: secretRedeemCode,
          sourceUser: user.uid,
          status: 'earned_for_admin',
          timestamp: new Date().toISOString()
        });

        setIsAdLoading(false);
        setShowAdminStatus(true); 
      } catch (error) {
        setIsAdLoading(false);
        showToast("System Error");
      }
    }, 5000);
  };

  if (loading) return (
    <div className="flex items-center justify-center h-screen bg-[#0b1120] text-white">
      <div className="w-12 h-12 border-4 border-blue-500 border-t-transparent rounded-full animate-spin"></div>
    </div>
  );

  return (
    <div className="min-h-screen bg-[#0b1120] text-slate-100 font-sans pb-24 max-w-md mx-auto shadow-2xl relative overflow-x-hidden">
      
      {/* Header */}
      <div className="sticky top-0 z-50 bg-[#0b1120]/95 backdrop-blur-md border-b border-slate-800/50 p-4 flex justify-between items-center">
        <div className="flex items-center gap-2">
          <div className="bg-blue-600 p-1.5 rounded-lg">
            <Trophy className="text-white w-5 h-5" />
          </div>
          <span className="font-black text-lg tracking-tight">ADS REWARD PRO</span>
        </div>
        <div className="bg-slate-800/80 px-4 py-1.5 rounded-full border border-slate-700 flex items-center gap-2">
          <Coins className="text-yellow-400 w-4 h-4" />
          <span className="font-bold text-sm">{userData.points || 0}</span>
        </div>
      </div>

      {/* Admin Notification Modal */}
      {showAdminStatus && (
        <div className="fixed inset-0 z-[150] flex items-center justify-center p-4">
          <div className="absolute inset-0 bg-black/90 backdrop-blur-sm" onClick={() => setShowAdminStatus(false)}></div>
          <div className="relative bg-slate-900 border border-blue-500/30 w-full max-w-sm rounded-[2.5rem] p-8 text-center animate-in zoom-in duration-300">
            <div className="w-20 h-20 bg-blue-500/20 rounded-full mx-auto mb-6 flex items-center justify-center">
              <CheckCircle size={44} className="text-blue-500" />
            </div>
            <h2 className="text-2xl font-black text-white">Thank You!</h2>
            <p className="text-slate-400 text-sm mt-4 leading-relaxed">
              Your ad viewing is complete. The reward has been successfully registered in the system.
            </p>
            <button 
              onClick={() => setShowAdminStatus(false)}
              className="mt-8 w-full bg-blue-600 py-4 rounded-2xl font-black hover:bg-blue-500 transition-all active:scale-95 shadow-lg shadow-blue-900/20"
            >
              Close
            </button>
          </div>
        </div>
      )}

      {/* Ad Loading Overlay */}
      {isAdLoading && (
        <div className="fixed inset-0 z-[200] bg-black/98 flex flex-col items-center justify-center p-8 text-center">
          <div className="relative mb-10">
            <div className="w-24 h-24 border-4 border-blue-500/20 rounded-full"></div>
            <div className="w-24 h-24 border-4 border-blue-500 border-t-transparent rounded-full animate-spin absolute top-0 left-0"></div>
            <MonitorPlay size={32} className="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 text-blue-500 animate-pulse" />
          </div>
          <h2 className="text-2xl font-black mb-3 tracking-widest uppercase">Playing Ad...</h2>
          <p className="text-slate-500 text-sm max-w-[200px] leading-relaxed">
            Please wait, the reward code will be sent automatically once the ad finishes.
          </p>
        </div>
      )}

      {/* Main Content */}
      <div className="p-6">
        {activeTab === 'home' && (
          <div className="space-y-8 animate-in fade-in duration-700">
            
            {/* Main Ad Button */}
            <div className="relative group">
              <div className="absolute -inset-1 bg-gradient-to-r from-blue-600 to-purple-600 rounded-[2.5rem] blur opacity-25 group-hover:opacity-50 transition duration-1000"></div>
              <div className="relative bg-slate-900 border border-slate-800 rounded-[2.5rem] p-8 overflow-hidden">
                <div className="relative z-10 flex flex-col items-center text-center">
                  <div className="bg-blue-500/10 p-4 rounded-3xl mb-6">
                    <Key size={40} className="text-blue-500" />
                  </div>
                  <h3 className="text-2xl font-black text-white mb-2 italic">GENERATE ADMIN CODE</h3>
                  <p className="text-slate-400 text-xs mb-8 max-w-[200px]">Watch an ad to generate a redeem code directly for the Admin</p>
                  
                  <button 
                    onClick={handleWatchAdAndSendToAdmin}
                    className="w-full bg-blue-600 hover:bg-blue-500 text-white py-5 rounded-[1.5rem] font-black text-sm flex items-center justify-center gap-3 transition-all active:scale-95 shadow-xl shadow-blue-900/40"
                  >
                    <MonitorPlay size={20} /> WATCH & EARN FOR ADMIN
                  </button>
                </div>
                {/* Decoration */}
                <div className="absolute -right-10 -bottom-10 w-40 h-40 bg-blue-600/5 rounded-full blur-3xl"></div>
              </div>
            </div>

            {/* Additional Features */}
            <div className="grid grid-cols-2 gap-4">
              <div className="bg-slate-800/40 border border-slate-700/50 p-6 rounded-[2rem] text-center hover:border-blue-500/30 transition-colors">
                <div className="w-12 h-12 bg-purple-500/10 rounded-2xl flex items-center justify-center mx-auto mb-3">
                  <RotateCw size={24} className="text-purple-500" />
                </div>
                <p className="text-xs font-black uppercase text-slate-400">Daily Spin</p>
              </div>
              <div className="bg-slate-800/40 border border-slate-700/50 p-6 rounded-[2rem] text-center hover:border-blue-500/30 transition-colors">
                <div className="w-12 h-12 bg-green-500/10 rounded-2xl flex items-center justify-center mx-auto mb-3">
                  <Share2 size={24} className="text-green-500" />
                </div>
                <p className="text-xs font-black uppercase text-slate-400">Share App</p>
              </div>
            </div>
          </div>
        )}

        {/* Profile Tab */}
        {activeTab === 'profile' && (
          <div className="space-y-6 animate-in slide-in-from-bottom-10">
            <div className="bg-slate-900 border border-slate-800 rounded-[3rem] p-10 text-center relative">
              <div className="w-28 h-28 bg-gradient-to-tr from-blue-600 to-indigo-600 rounded-full mx-auto mb-6 p-1">
                <div className="bg-[#0b1120] w-full h-full rounded-full flex items-center justify-center">
                  <User size={48} className="text-blue-500" />
                </div>
              </div>
              <h2 className="text-2xl font-black">User Profile</h2>
              <p className="text-[10px] text-slate-500 mt-2 font-mono uppercase tracking-widest">ID: {user?.uid.slice(0, 15)}</p>
            </div>

            <div className="bg-slate-800/20 border border-slate-700/40 rounded-[2rem] p-6">
              <h3 className="text-xs font-black text-slate-500 uppercase tracking-widest mb-4 flex items-center gap-2">
                <Timer size={14} /> Recent Activity
              </h3>
              <div className="space-y-3">
                <div className="p-4 bg-slate-800/40 rounded-2xl flex justify-between items-center">
                  <span className="text-xs font-bold">Ad Rewards Sent to Admin</span>
                  <CheckCircle size={16} className="text-blue-500" />
                </div>
              </div>
            </div>
          </div>
        )}
      </div>

      {/* Navigation Bar */}
      <div className="fixed bottom-8 left-1/2 -translate-x-1/2 w-[85%] max-w-[320px] bg-slate-900/90 backdrop-blur-2xl border border-white/5 rounded-[2.5rem] p-3 flex justify-around items-center z-50 shadow-2xl">
        <button 
          onClick={() => setActiveTab('home')} 
          className={`p-4 rounded-full transition-all duration-300 ${activeTab === 'home' ? 'bg-blue-600 text-white shadow-lg shadow-blue-900/40' : 'text-slate-500'}`}
        >
          <Home size={22} />
        </button>
        <button 
          onClick={() => setActiveTab('profile')} 
          className={`p-4 rounded-full transition-all duration-300 ${activeTab === 'profile' ? 'bg-blue-600 text-white shadow-lg shadow-blue-900/40' : 'text-slate-500'}`}
        >
          <User size={22} />
        </button>
      </div>

      {/* Custom Toast Message */}
      {message && (
        <div className="fixed top-10 left-1/2 -translate-x-1/2 bg-slate-800 border border-slate-700 text-white px-6 py-3 rounded-2xl text-xs font-bold shadow-2xl z-[200] animate-bounce">
          {message}
        </div>
      )}
    </div>
  );
}


