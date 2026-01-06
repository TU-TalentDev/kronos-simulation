import React, { useState, useEffect, useCallback } from 'react';
import { initializeApp } from 'firebase/app';
import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from 'firebase/auth';
import { getFirestore } from 'firebase/firestore';

// --- Global Constants ---
const TIME_OFF_TYPES = [
  { value: 'floating_holiday', label: 'Floating Holiday' },
  { value: 'vacation', label: 'Vacation' },
  { value: 'sick_time', label: 'Sick Time' },
  { value: 'bereavement', label: 'Bereavement' },
];

const REQUEST_TYPES = [
  { value: 'full_day', label: 'Full Day' },
  { value: 'partial_day', label: 'Partial Day' },
  { value: 'multiple_days', label: 'Multiple Days' },
];

// Initial Accrual Data (UPDATED BALANCES)
const initialAccrualData = [
    { name: 'Floating Holiday', key: 'floating_holiday', balance: 7.50, period: 'Jul 1 2025 - Jul 1 2026', color: 'text-pink-600' },
    { name: 'Vacation', key: 'vacation', balance: 0.00, period: 'Oct 20 2025 - Oct 20 2026', color: 'text-blue-600' }, 
    { name: 'Sick', key: 'sick_time', balance: 3.75, period: 'Jul 1 2025 - Jul 1 2026', color: 'text-green-600' }, 
];


// --- Subcomponent: TimeOffConfirmationModal ---
const TimeOffConfirmationModal = ({ onClose }) => {
    return (
        <div className="absolute inset-0 bg-gray-700 bg-opacity-70 flex items-center justify-center p-4 font-sans z-50">
            <div className="max-w-xs w-full bg-white rounded-lg shadow-2xl overflow-hidden transform transition-all duration-300">
                <div className="p-6 flex flex-col items-center text-center">
                    {/* Checkmark Circle Icon */}
                    <div className="w-16 h-16 rounded-full border-2 border-green-500 flex items-center justify-center mb-4">
                        <svg className="w-10 h-10 text-green-500" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M5 13l4 4L19 7"></path></svg>
                    </div>
                    <h2 className="text-xl font-bold text-gray-800 mb-1">Done!</h2>
                    <p className="text-sm text-gray-600">Request submitted successfully</p>
                </div>
                
                <div className="p-3 bg-gray-50 border-t border-gray-200 flex justify-end">
                    <button
                        onClick={onClose}
                        className="py-2 px-4 text-sm font-medium rounded-lg text-white bg-blue-500 hover:bg-blue-600 transition duration-150"
                    >
                        OK
                    </button>
                </div>
            </div>
        </div>
    );
};


// --- Subcomponent: TimeOffRequestModal (The Form/Modal) ---
// MODIFIED: Added accruals prop
const TimeOffRequestModal = ({ onClose, onSuccess, userId, isAuthReady, accruals }) => {
  const [form, setForm] = useState({
    timeOffType: 'floating_holiday',
    requestType: 'full_day',
    startDate: '',
    endDate: '',
    reason: '',
    hoursPerDay: '7.50',
  });

  const [isSubmitting, setIsSubmitting] = useState(false);
  const [message, setMessage] = useState('');
  
  const handleChange = (e) => {
    const { name, value } = e.target;
    setForm(prevForm => ({ ...prevForm, [name]: value }));
    setMessage('');
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    setIsSubmitting(true);
    setMessage('');

    // Simple validation (can be expanded)
    if (!form.timeOffType || !form.requestType || !form.startDate || !form.reason || 
        (form.requestType === 'multiple_days' && !form.endDate)) {
      setMessage('❗ Error: Please fill out all required fields.');
      setIsSubmitting(false);
      return;
    }

    // Determine the hours to deduct
    let hoursToDeduct = 0;
    if (form.requestType === 'full_day') {
        // Full day is fixed at 7.50 for simulation
        hoursToDeduct = 7.50; 
    } else {
        // Partial or multiple days use the hoursPerDay field
        hoursToDeduct = parseFloat(form.hoursPerDay) || 0;
        // NOTE: For multiple days, this should multiply by the number of days, 
        // but for this simulation, we'll just use the per-day amount once for simplicity.
    }
    
    // --- Validation Check against available balance ---
    const selectedAccrual = accruals.find(a => a.key === form.timeOffType);
    const availableBalance = selectedAccrual ? selectedAccrual.balance : 0;
    
    // Check for Floating Holiday (needs full 7.50 hours)
    if (form.timeOffType === 'floating_holiday' && availableBalance < 7.50) {
        setMessage('❗ Error: Insufficient Floating Holiday hours. You must have a full day (7.50 hours) available.');
        setIsSubmitting(false);
        return;
    } 
    // General check for Sick Time, Vacation, etc.
    if (form.timeOffType !== 'floating_holiday' && hoursToDeduct > availableBalance) {
        setMessage(`❗ Error: Requested time (${hoursToDeduct.toFixed(2)} hrs) exceeds available balance (${availableBalance.toFixed(2)} hrs).`);
        setIsSubmitting(false);
        return;
    }
    // --- END Validation Check ---


    const requestData = {
      ...form,
      hoursRequestedForDeduction: hoursToDeduct,
      userId: userId || 'anonymous',
      submissionDate: new Date().toISOString(),
    };

    // Simulate API call and success state
    await new Promise(resolve => setTimeout(resolve, 1500)); 
    console.log('Time Off Request Submitted:', requestData);
    
    // 1. Trigger the success state in the parent component, passing the type AND the hours to deduct
    onSuccess(form.timeOffType, hoursToDeduct); 
    // 2. Close the current request modal
    onClose();

    setIsSubmitting(false);
  };

  const isFormValid = form.timeOffType && form.requestType && form.startDate && form.reason && 
                      (form.requestType !== 'multiple_days' || (form.requestType === 'multiple_days' && form.endDate));
  
  const baseInputClasses = "w-full rounded border border-gray-300 p-2 text-gray-800 transition duration-150 focus:border-blue-500 focus:ring-2 focus:ring-blue-200";
  const labelClasses = "block text-sm font-medium text-gray-700 mt-2";
  const inputContainerClasses = "flex flex-col";

  const renderDateTimeInputs = () => {
    switch (form.requestType) {
      case 'full_day':
        return (
          <div className="grid grid-cols-2 gap-4">
            <div className={inputContainerClasses}>
              <label htmlFor="startDate" className={labelClasses}>Date *</label>
              <input type="date" name="startDate" id="startDate" value={form.startDate} onChange={handleChange} className={baseInputClasses} required />
            </div>
            <div className={inputContainerClasses}>
              <label htmlFor="totalHours" className={labelClasses}>Total</label>
              <input 
                type="number" 
                id="totalHours" 
                value="7.50"
                disabled 
                className={baseInputClasses + " bg-gray-100"} 
              />
            </div>
          </div>
        );

      case 'partial_day':
        return (
          <div className="grid grid-cols-2 gap-4">
            <div className={inputContainerClasses}>
                <label htmlFor="startDate" className={labelClasses}>Date *</label>
                <input type="date" name="startDate" id="startDate" value={form.startDate} onChange={handleChange} className={baseInputClasses} required />
            </div>
            <div className={inputContainerClasses}>
                <label htmlFor="hoursPerDay" className={labelClasses}>Hours Requested *</label>
                <input type="number" name="hoursPerDay" id="hoursPerDay" value={form.hoursPerDay} onChange={handleChange} className={baseInputClasses} required />
            </div>
          </div>
        );

      case 'multiple_days':
        return (
          <div className="grid grid-cols-2 gap-4">
            <div className={inputContainerClasses}>
              <label htmlFor="startDate" className={labelClasses}>From *</label>
              <input type="date" name="startDate" id="startDate" value={form.startDate} onChange={handleChange} className={baseInputClasses} required />
            </div>
            <div className={inputContainerClasses}>
              <label htmlFor="endDate" className={labelClasses}>To *</label>
              <input type="date" name="endDate" id="endDate" value={form.endDate} onChange={handleChange} className={baseInputClasses} required />
            </div>
            <div className="col-span-2">
                <div className={inputContainerClasses}>
                    <label htmlFor="hoursPerDay" className={labelClasses}>Hours Per Day *</label>
                    <input type="number" name="hoursPerDay" id="hoursPerDay" value={form.hoursPerDay} onChange={handleChange} className={baseInputClasses} required />
                </div>
            </div>
          </div>
        );

      default:
        return null;
    }
  };


  return (
    // Simulating the dim background for the modal
    <div className="absolute inset-0 bg-gray-700 bg-opacity-70 flex items-center justify-center p-4 font-sans z-50">
      
      {/* The Modal Container, styled like the Kronos window */}
      <div className="max-w-md w-full bg-white rounded-lg shadow-2xl overflow-hidden transform transition-all duration-300">
        
        {/* Modal Header */}
        <div className="p-4 flex justify-between items-center border-b border-gray-200">
            <h1 className="text-xl font-semibold text-gray-800">
                Request Time Off
            </h1>
            {/* Close Icon (X) */}
            <button 
                onClick={onClose}
                className="text-gray-500 hover:text-gray-700 transition duration-150 text-3xl leading-none"
                aria-label="Close"
            >
                &times;
            </button>
        </div>

        {/* Schedule Bar Simulation (WED DEC 3) */}
        <div className="p-4 border-b border-gray-200">
            <p className="text-sm font-bold text-gray-800 mb-2">WED DEC 3</p>
            <div className="h-12 bg-gray-100 border border-gray-300 relative">
                <div className="absolute left-0 right-0 top-0 text-xs text-gray-500 flex justify-between px-1">
                    <span>12 am</span>
                    <span>6 am</span>
                    <span>12 pm</span>
                    <span>6 pm</span>
                    <span>12 am</span>
                </div>
                {/* Simulated shift bar (blue block) */}
                <div className="h-2 bg-blue-400 absolute bottom-0" style={{ width: '33%', left: '25%' }}></div>
                <span className="absolute bottom-1 left-1 text-xs text-blue-700">(Sched: 0.00hrs)</span> 
            </div>
        </div>


        <form onSubmit={handleSubmit} className="p-4 space-y-4">
            
            {/* Time Off Type & Request Type */}
            <div className="grid grid-cols-2 gap-4">
            
            {/* Time Off Type Dropdown - Complex Kronos input simulation */}
            <div className="col-span-1">
                <label htmlFor="timeOffType" className="block text-sm font-medium text-gray-700">
                Time Off Type *
                </label>
                <div className="relative">
                    <select
                    id="timeOffType"
                    name="timeOffType"
                    value={form.timeOffType}
                    onChange={handleChange}
                    className={baseInputClasses + " appearance-none"} 
                    required
                    >
                    {TIME_OFF_TYPES.map(type => (
                        <option key={type.value} value={type.value}>
                        {type.label}
                        </option>
                    ))}
                    </select>
                    {/* Simulated Kronos buttons (X and magnifying glass) */}
                    <div className="absolute inset-y-0 right-0 flex items-center pr-2 pointer-events-none space-x-1">
                         <span className="text-gray-400 text-lg pointer-events-auto cursor-pointer">&times;</span>
                         <span className="text-gray-400 text-lg pointer-events-auto cursor-pointer">&#128269;</span>
                    </div>
                </div>
            </div>

            {/* Request Type Dropdown */}
            <div className="col-span-1">
                <label htmlFor="requestType" className="block text-sm font-medium text-gray-700">
                Request Type *
                </label>
                <select
                id="requestType"
                name="requestType"
                value={form.requestType}
                onChange={handleChange}
                className={baseInputClasses}
                required
                >
                {REQUEST_TYPES.map(type => (
                    <option key={type.value} value={type.value}>
                    {type.label}
                    </option>
                ))}
                </select>
            </div>
            </div>

            {/* Date/Time Inputs (Conditionally Rendered) */}
            {renderDateTimeInputs()}
            
            {/* Projected Balance Section */}
            <div className="mt-4 border-t border-gray-100 pt-4">
                <p className="text-sm font-semibold text-gray-800 mb-2">Projected balance</p>
                <div className="grid grid-cols-3 gap-4 items-end">
                    <div className="col-span-1">
                        <label className="block text-xs text-gray-500">Start Balance</label>
                        <input type="text" value="--" disabled className="w-full rounded border border-gray-300 p-2 bg-gray-100 text-gray-500" />
                    </div>
                    <div className="col-span-1">
                        <label className="block text-xs text-gray-500">End Balance</label>
                        <input type="text" value="--" disabled className="w-full rounded border border-gray-300 p-2 bg-gray-100 text-gray-500" />
                    </div>
                    <div className="col-span-1 flex justify-start items-end h-full">
                        <button type="button" className="text-sm text-blue-600 border border-transparent rounded px-2 py-1 hover:bg-blue-50 disabled:text-gray-400" disabled={!form.startDate}>
                            Calculate
                        </button>
                    </div>
                </div>
            </div>


            {/* Comment Textarea */}
            <div className="pt-2">
            <label htmlFor="reason" className="block text-sm font-medium text-gray-700">
                Comment *
            </label>
            <div className="mt-1 relative">
                <textarea
                id="reason"
                name="reason"
                rows="3"
                value={form.reason}
                onChange={handleChange}
                className="block w-full rounded border border-gray-300 p-3 resize-none focus:border-blue-500 focus:ring-2 focus:ring-200"
                placeholder="Required comment for the absence."
                required
                ></textarea>
                {/* Simulated Quick Action Icons */}
                <div className="absolute bottom-2 right-2 flex text-gray-500 space-x-2">
                    {/* Bullet List Icon */}
                    <svg className="w-5 h-5 cursor-pointer hover:text-blue-500" fill="currentColor" viewBox="0 0 24 24"><path d="M7 6h10v2H7V6zm0 4h10v2H7v-2zm0 4h10v2H7v-2zm-3-8h2v2H4V6zm0 4h2v2H4v-2zm0 4h2v2H4v-2z"/></svg>
                    {/* Globe/Translate Icon */}
                    <svg className="w-5 h-5 cursor-pointer hover:text-green-500" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-1 17.93c-3.95-.49-7-3.95-7-7.93 0-.62.08-1.22.21-1.79l4.58 4.58-1.79 1.79zM12 20c-1.12 0-2.18-.18-3.15-.5L14.7 9.35c.32 1.35.32 2.75 0 4.1L12 20zm5.66-2.58l-1.79-1.79 4.58-4.58c.13.57.21 1.17.21 1.79 0 3.98-3.05 7.44-7 7.93zM20.21 10.29l-4.58-4.58 1.79-1.79c3.95.49 7 3.95 7 7.93 0 .62-.08 1.22-.21 1.79zM3.79 13.71l4.58-4.58 1.79 1.79c-.49 3.95-3.95 7-7.93 7-.62 0-1.22-.08-1.79-.21zM9.35 9.35l5.31 5.31c1.12-1.12 1.12-2.92 0-4.04l-5.31-5.31c.97.32 1.93.5 2.91.5s1.94-.18 2.91-.5l-5.83 5.83z"/></svg>
                </div>
            </div>
            </div>

            {/* Submission Message (For errors and success) */}
            {message && (
                <div className={`p-3 rounded-lg text-sm font-medium ${message.startsWith('✅') ? 'bg-green-100 text-green-700 border border-green-300' : 'bg-red-100 text-red-700 border border-red-300'}`}>
                    {message}
                </div>
            )}
        </form>

        {/* Footer Buttons - Kronos Style */}
        <div className="p-4 bg-gray-50 border-t border-gray-200 flex justify-end space-x-3">
            <button
                type="button" 
                onClick={handleSubmit} // Trigger handleSubmit for validation
                className={`py-2 px-4 text-sm font-medium rounded-lg text-white ${isFormValid && !isSubmitting ? 'bg-blue-500 hover:bg-blue-600' : 'bg-gray-400 cursor-not-allowed'}`}
                disabled={!isFormValid || isSubmitting || !isAuthReady}
            >
                {isSubmitting ? 'Submitting...' : 'Submit Request'}
            </button>
            <button
                type="button" 
                onClick={onClose}
                className="py-2 px-4 text-sm font-medium rounded-lg text-blue-600 border border-blue-200 bg-white hover:bg-blue-50 transition duration-150"
            >
                Cancel
            </button>
        </div>
      </div>
    </div>
  );
};


// --- Subcomponent: KronosDashboardView (The main blue/gray dashboard) ---
const KronosDashboardView = ({ userId, isAuthReady }) => {
    const [showModal, setShowModal] = useState(false);
    const [showConfirmation, setShowConfirmation] = useState(false); 
    const [accruals, setAccruals] = useState(initialAccrualData); // Accrual data managed by state

    // Function to close the main request modal
    const closeModal = useCallback(() => setShowModal(false), []);
    
    // Function to handle successful submission: updates accrual state and shows confirmation
    const handleSuccess = useCallback((timeOffType, hoursRequested) => { 
        // 1. Show confirmation modal
        setShowConfirmation(true); 
        
        // 2. Update accrual balances
        setAccruals(prevAccruals => {
            return prevAccruals.map(accrual => {
                if (accrual.key === timeOffType) {
                    let newBalance = accrual.balance;
                    
                    if (timeOffType === 'floating_holiday') {
                        // Floating Holiday must drop entirely to 0.00
                        newBalance = 0.00;
                    } else if (timeOffType === 'sick_time' || timeOffType === 'vacation') {
                        // Deduct the specific hours requested 
                        const deduction = hoursRequested; 
                        newBalance = Math.max(0, accrual.balance - deduction); // Prevent negative balance
                    }
                    
                    return { 
                        ...accrual, 
                        balance: parseFloat(newBalance.toFixed(2)) // Keep two decimal places
                    };
                }
                return accrual;
            });
        });

    }, []);

    // Function to open the main request modal
    const openModal = useCallback((initialType = 'floating_holiday') => {
        setShowModal(true);
        setShowConfirmation(false); // Ensure confirmation is hidden if modal is re-opened
    }, []);

    // Function to close the confirmation modal
    const closeConfirmation = useCallback(() => setShowConfirmation(false), []);


    const currentDate = new Date().toLocaleDateString('en-US', { weekday: 'long', month: 'short', day: 'numeric' }).toUpperCase();
    const currentTime = new Date().toLocaleTimeString('en-US', { hour: '2-digit', minute: '2-digit', hour12: true });

    return (
        <div className="min-h-screen bg-gray-100 font-sans text-gray-800">
            
            {/* Top Header Bar */}
            <div className="bg-white border-b border-gray-200 shadow-md">
                <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-14 flex items-center justify-between">
                <div className="flex items-center space-x-2">
                    {/* Workforce Ready Logo Simulation */}
                    <svg className="w-6 h-6 text-green-700" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg"><path d="M10 2a8 8 0 100 16 8 8 0 000-16zm-3.5 9.5a1 1 0 11-2 0 1 1 0 012 0zm7 0a1 1 0 11-2 0 1 1 0 012 0zM10 5a1 1 0 00-1 1v2a1 1 0 002 0V6a1 1 0 00-1-1z"/></svg>
                    <span className="text-sm font-semibold text-gray-700">Workforce Ready</span>
                    <span className="text-xs text-gray-500">12:08 PM (Central)</span>
                </div>
                <div className="flex items-center space-x-4">
                    <input 
                        type="search" 
                        placeholder="Search" 
                        className="border border-gray-300 rounded-full px-4 py-1 text-sm focus:ring-blue-500 focus:border-blue-500 w-40 hidden sm:block" 
                    />
                    {/* User Icon & Name */}
                    <div className="flex items-center space-x-2 cursor-pointer">
                    <span className="text-sm">JP</span>
                    <div className="w-8 h-8 rounded-full bg-blue-500 text-white flex items-center justify-center font-bold text-xs">JP</div>
                    </div>
                </div>
                </div>
            </div>

            {/* Main Content Area */}
            <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6">
                
                {/* Greeting Area */}
                <h1 className="text-3xl font-light text-gray-900 mb-6">
                Good afternoon, Javier
                </h1>

                {/* Home/Settings Tabs */}
                <div className="flex border-b border-gray-300 mb-6">
                    <div className="px-4 py-2 border-b-2 border-blue-600 text-blue-600 font-medium text-sm cursor-pointer">Home</div>
                    <div className="px-4 py-2 text-gray-500 text-sm cursor-not-allowed">
                        <svg className="w-5 h-5 inline mr-1" fill="currentColor" viewBox="0 0 20 20"><path d="M11 3a1 1 0 100 2h3a1 1 0 100-2h-3zM7.707 9.293a1 1 0 00-1.414 1.414l3 3a1 1 0 001.414 0l3-3a1 1 0 10-1.414-1.414L10 10.586l-2.293-2.293z" clipRule="evenodd" fillRule="evenodd"/></svg>
                        My Account
                    </div>
                </div>


                {/* Widgets Grid */}
                <div className="grid grid-cols-1 md:grid-cols-3 gap-6">

                {/* 1. Clock Widget */}
                <div className="bg-white p-6 rounded-lg shadow">
                    <h2 className="text-sm font-semibold text-gray-700 mb-4">Clock</h2>
                    <div className="text-center">
                    <p className="text-lg text-gray-500">{currentDate}</p>
                    <p className="text-5xl font-light text-gray-900 my-2">{currentTime}</p>
                    <p className="text-sm text-gray-500">[ Central ]</p>
                    <button className="mt-4 text-blue-600 text-sm hover:underline">View my timesheet</button>
                    </div>
                </div>

                {/* 2. My Accrual Balances Widget (Now uses state: `accruals`) */}
                <div className="bg-white p-6 rounded-lg shadow overflow-y-auto max-h-96">
                    
                    <h2 className="text-base font-bold text-gray-800 mb-2">My accrual balances &gt;</h2>
                    
                    {/* Request Floating Holiday Button */}
                    <button 
                        onClick={() => openModal('floating_holiday')} 
                        className="bg-blue-500 hover:bg-blue-600 text-white text-sm font-medium py-1.5 px-3 rounded-full shadow-md transition duration-150 mb-4"
                        disabled={!isAuthReady}
                    >
                        Request Floating Holiday
                    </button>
                    
                    {accruals.map((accrual) => (
                    <div key={accrual.name} className="py-3 border-b border-gray-100 last:border-b-0">
                        <p className={`text-base font-semibold ${accrual.color}`}>{accrual.name}
                        <svg className="w-3 h-3 inline ml-1 text-gray-400" fill="currentColor" viewBox="0 0 20 20"><path d="M10 18a8 8 0 100-16 8 8 0 000 16zM9 9a1 1 0 112 0v4a1 1 0 11-2 0V9zm0 7a1 1 0 112 0 1 1 0 01-2 0z"/></svg>
                        </p>
                        <p className={`text-3xl font-light ${accrual.color}`}>{accrual.balance.toFixed(2)}</p>
                        <p className="text-xs text-gray-500">hours available</p>
                        <p className="text-xs text-gray-400 mt-1">{accrual.period}</p>
                    </div>
                    ))}
                </div>

                {/* 3. Announcements Widget */}
                <div className="bg-white p-6 rounded-lg shadow">
                    <h2 className="text-sm font-semibold text-gray-700 mb-4">Announcements &raquo;</h2>
                    <p className="text-sm font-medium text-gray-800 mb-2">Monthly Employee Announcement</p>
                    <p className="text-xs text-gray-500">
                    Exempt employees should approve their November 2025 time sheet by December 3, 2025.
                    Click the blue paperclip in the top right corner of this screen to access job details.
                    </p>
                    <button className="mt-4 text-blue-600 text-xs hover:underline">Show more</button>
                </div>
                
                {/* 4. Links Widget (Below Clock) */}
                <div className="bg-white p-6 rounded-lg shadow">
                    <h2 className="text-sm font-semibold text-gray-700 mb-4">Links</h2>
                    <ul className="text-sm space-y-2">
                        <li><button className="text-blue-600 hover:underline">Timesheet</button></li>
                        <li><button className="text-blue-600 hover:underline">Current Timesheet</button></li>
                        <li><button className="text-blue-600 hover:underline">Change Requests</button></li>
                        <li className="font-bold text-gray-800 pt-2">Time Off</li>
                        {/* Request Link still calls openModal, defaults to Floating Holiday */}
                        <li><button onClick={() => openModal()} className="text-blue-600 hover:underline">Request</button></li>
                        {/* Specific Sick Time Request to easily test the deduction */}
                        <li><button onClick={() => openModal('sick_time')} className="text-blue-600 hover:underline">Request Sick Time</button></li>

                    </ul>
                </div>

                {/* 5. My Mailbox Widget (Below Accruals) */}
                <div className="bg-white p-6 rounded-lg shadow col-span-2">
                    <h2 className="text-sm font-semibold text-gray-700 mb-4">My mailbox &raquo;</h2>
                    <div className="border border-gray-200 rounded-lg p-4 text-center">
                        <p className="text-gray-500 text-sm">You're all caught up!</p>
                        <p className="text-xs text-gray-400">Check back later for new messages.</p>
                    </div>
                </div>

                </div>

                {/* User ID Display for Debug/Reference */}
                <p className="mt-8 text-xs text-gray-400">
                    Current User ID: {userId || 'Authenticating...'} (App ID: {typeof __app_id !== 'undefined' ? __app_id : 'default-app-id'})
                </p>
            </div>


            {/* Conditional Modal Rendering */}
            {showModal && (
                <TimeOffRequestModal 
                onClose={closeModal} 
                onSuccess={handleSuccess}
                userId={userId} 
                isAuthReady={isAuthReady} 
                accruals={accruals} // Pass the accruals state for validation
                />
            )}
            
            {/* Conditional Confirmation Modal Rendering */}
            {showConfirmation && (
                <TimeOffConfirmationModal
                    onClose={closeConfirmation}
                />
            )}
        </div>
    );
};


// --- Subcomponent: TulaneGibsonPortalView (The initial landing page) ---
const TulaneGibsonPortalView = ({ onAccessKronos }) => {
    const campusImageUrl = "https://placehold.co/1000x500/006633/ffffff?text=Tulane+Uptown+Campus+Background";
    
    const tulaneGreen = '#006633';
    const tulaneBlue = '#4a90e2'; 
    
    return (
        <div className="min-h-screen font-sans text-gray-800 bg-white">
            
            {/* Top Bar (Blue/Green) */}
            <div className="bg-blue-800 h-10 flex items-center justify-end pr-4">
                <div className="text-white text-sm flex items-center space-x-2">
                    <span>0</span>
                    <span>Javier E Pineda</span>
                    {/* Down arrow icon */}
                    <svg className="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M19 9l-7 7-7-7"></path></svg>
                </div>
            </div>

            {/* Navigation Bar (Green) */}
            <div className="shadow" style={{ backgroundColor: tulaneGreen }}>
                <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-12 flex items-center space-x-6">
                    {/* Gibson Logo / Text */}
                    <div className="flex items-center space-x-2 text-white font-serif font-bold text-xl">
                        <div className="w-8 h-8 rounded-full bg-white flex items-center justify-center">
                            {/* Simple T Shield Icon approximation */}
                            <svg className="w-5 h-5 text-green-700" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2L3 6v12l9 4 9-4V6l-9-4zm-1 14h2v-4h-2v4zm0-6h2V8h-2v2z"/></svg>
                        </div>
                        <span>Gibson</span>
                    </div>
                    
                    {/* Nav Links */}
                    <nav className="flex space-x-4 h-full text-sm">
                        <div className="px-3 flex items-center text-white border-b-4 border-white font-semibold cursor-pointer">Home</div>
                        <div className="px-3 flex items-center text-white text-opacity-80 hover:text-opacity-100 cursor-pointer">Faculty</div>
                        <div className="px-3 flex items-center text-white text-opacity-80 hover:text-opacity-100 cursor-pointer">Staff</div>
                        <div className="px-3 flex items-center text-white text-opacity-80 hover:text-opacity-100 cursor-pointer">Billing</div>
                        <div className="px-3 flex items-center text-white text-opacity-80 hover:text-opacity-100 cursor-pointer">Alumni</div>
                        <div className="px-3 flex items-center text-white text-opacity-80 hover:text-opacity-100 cursor-pointer">Financial Aid</div>
                    </nav>
                </div>
            </div>

            {/* Main Content / Campus Image Section */}
            <div className="relative w-full overflow-hidden" style={{ maxHeight: '500px' }}>
                <img src={campusImageUrl} alt="Tulane Campus" className="w-full h-auto object-cover" />
                
                {/* Overlay Text Box (Bottom Left) */}
                <div className="absolute inset-0 bg-black bg-opacity-30 flex items-end p-10">
                    <div className="max-w-md bg-transparent p-4">
                        <h2 className="text-3xl font-bold text-white mb-3">Tulane Campus</h2>
                        <p className="text-white text-sm mb-4 leading-relaxed">
                            In 1894 the College of Technology formed, which would later become the School of Engineering. In the same year, the University moved to its present-day Uptown campus on historic St. Charles Avenue, five miles by streetcar from Downtown New Orleans.
                        </p>
                        <button 
                            className="py-2 px-6 rounded-md text-white font-semibold transition duration-200"
                            style={{ backgroundColor: tulaneBlue, hover: { backgroundColor: '#3878b7' } }}
                        >
                            Learn more
                        </button>
                    </div>
                </div>

                {/* Arrow Navigation (Simulated) */}
                <div className="absolute top-1/2 left-4 transform -translate-y-1/2 text-white text-4xl cursor-pointer opacity-70 hover:opacity-100">&lt;</div>
                <div className="absolute top-1/2 right-4 transform -translate-y-1/2 text-white text-4xl cursor-pointer opacity-70 hover:opacity-100">&gt;</div>
            </div>
            
            {/* Kronos Access Button Area (Green Bar) */}
            <div className="w-full h-16 flex items-center justify-center shadow-lg" style={{ backgroundColor: tulaneGreen }}>
                <button
                    onClick={onAccessKronos}
                    className="py-2 px-10 text-white font-bold text-xl rounded-lg transition duration-150 transform hover:scale-105"
                    style={{ backgroundColor: 'rgba(255, 255, 255, 0.1)', border: '1px solid rgba(255, 255, 255, 0.3)' }}
                >
                    Kronos
                </button>
            </div>

            {/* Footer Links (Staff, Student, etc.) */}
            <div className="w-full h-16 flex justify-center text-white text-lg font-semibold">
                <div className="flex w-full max-w-7xl mx-auto">
                    <div className="flex-1 flex items-center justify-center cursor-pointer" style={{ backgroundColor: tulaneGreen }}>Student</div>
                    <div className="flex-1 flex items-center justify-center cursor-pointer" style={{ backgroundColor: tulaneGreen }}>Faculty</div>
                    <div className="flex-1 flex items-center justify-center cursor-pointer" style={{ backgroundColor: tulaneGreen }}>Staff</div>
                    <div className="flex-1 flex items-center justify-center cursor-pointer" style={{ backgroundColor: tulaneGreen }}>Alumni</div>
                    <div className="flex-1 flex items-center justify-center cursor-pointer" style={{ backgroundColor: tulaneGreen }}>Applicant</div>
                </div>
            </div>

            {/* Placeholder for actual footer content */}
            <div className="p-10 text-center text-sm text-gray-500">
                &copy; {new Date().getFullYear()} Tulane University. All rights reserved.
            </div>
        </div>
    );
};


// --- Main App Container (Handles View Switching and Firebase Init) ---
const App = () => {
    const [view, setView] = useState('portal'); // 'portal', 'loading', 'dashboard'
    const [userId, setUserId] = useState(null);
    const [isAuthReady, setIsAuthReady] = useState(false);
    
    // --- Firebase Setup ---
    useEffect(() => {
        if (view !== 'loading') return;

        let db, auth;
        const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : {};
        const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;

        const initializeFirebase = async () => {
            try {
                if (Object.keys(firebaseConfig).length > 0) {
                    const app = initializeApp(firebaseConfig);
                    db = getFirestore(app);
                    auth = getAuth(app);

                    const user = auth.currentUser;
                    if (user) {
                        setUserId(user.uid);
                    } else {
                        if (initialAuthToken) {
                            await signInWithCustomToken(auth, initialAuthToken);
                            setUserId(auth.currentUser.uid);
                        } else {
                            await signInAnonymously(auth);
                            setUserId(auth.currentUser.uid);
                        }
                    }
                } else {
                    console.warn("Firebase configuration not found. Running without authentication.");
                }
                setIsAuthReady(true);
                // Simulate a fast redirect after auth success
                setTimeout(() => setView('dashboard'), 500);
            } catch (error) {
                console.error("Firebase initialization failed:", error);
                setIsAuthReady(true);
                // Fallback to dashboard even on error for simulation continuity
                setTimeout(() => setView('dashboard'), 500);
            }
        };

        initializeFirebase();

    }, [view]);

    const handleAccessKronos = () => {
        setView('loading');
    };
    
    // --- View Rendering ---
    if (view === 'portal') {
        return <TulaneGibsonPortalView onAccessKronos={handleAccessKronos} />;
    }

    if (view === 'loading') {
        return (
            <div className="min-h-screen flex flex-col items-center justify-center bg-gray-100">
                <div className="animate-spin rounded-full h-16 w-16 border-t-4 border-b-4 border-blue-500"></div>
                <p className="mt-4 text-lg text-gray-600">
                    Signing in via Tulane SSO... Redirecting to Kronos...
                </p>
                <p className="mt-2 text-sm text-gray-400">
                    {isAuthReady ? 'Authentication complete.' : 'Establishing secure session...'}
                </p>
            </div>
        );
    }
    
    // Default to Dashboard
    return <KronosDashboardView userId={userId} isAuthReady={isAuthReady} />;
};

export default App;
