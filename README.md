import React, { useState, useMemo } from 'react';
import {
  StyleSheet,
  Text,
  View,
  Dimensions,
  ScrollView,
  TouchableOpacity,
  StatusBar, 
} from 'react-native';

type BatchValue = 'morning' | 'afternoon' | null;
type Student = { id: string; name: string; parentLabel: string }; 

// Get device width for responsive sizing
const { width } = Dimensions.get('window');

// --- Mock Student Data: Unified list (20 students) ---
const ALL_STUDENTS: Student[] = [
    { id: '1', name: 'Aarav Kumar', parentLabel: 'Parent: Anil' }, 
    { id: '2', name: 'Diya Kumar', parentLabel: 'Parent: Sunita' },
    { id: '3', name: 'Ananya Krishnan', parentLabel: 'Parent: Priya' },
    { id: '4', name: 'Child A1', parentLabel: 'Parent: John Doe' },
    { id: '5', name: 'Child A2', parentLabel: 'Parent: Jane Smith' },
    { id: '6', name: 'Child B1', parentLabel: 'Parent: Mark Lee' },
    { id: '7', name: 'Child B2', parentLabel: 'Parent: Sarah Kim' },
    { id: '8', name: 'Child C1', parentLabel: 'Parent: David Chen' },
    { id: '9', name: 'Priya Sharma', parentLabel: 'Parent: Rakesh' }, 
    { id: '10', name: 'Rahul Yadav', parentLabel: 'Parent: Sneha' },
    { id: '11', name: 'Zara Khan', parentLabel: 'Parent: Imran' }, 
    { id: '12', name: 'Vikram Singh', parentLabel: 'Parent: Geeta' },
    { id: '13', name: 'Neha Gupta', parentLabel: 'Parent: Akash' }, 
    { id: '14', name: 'Arjun Reddy', parentLabel: 'Parent: Latha' },
    { id: '15', name: 'Kavya Nair', parentLabel: 'Parent: Vijay' }, 
    { id: '16', name: 'Rohan Verma', parentLabel: 'Parent: Pooja' },
    { id: '17', name: 'Siya Patel', parentLabel: 'Parent: Deepak' }, 
    { id: '18', name: 'Aryan Mehta', parentLabel: 'Parent: Kavita' },
    { id: '19', name: 'Mira Choudhary', parentLabel: 'Parent: Gautam' }, 
    { id: '20', name: 'Vivek Kulkarni', parentLabel: 'Parent: Meena' },
];
// -------------------------

// --- Custom Icon Implementations ---

// Custom Back Icon (Using standard bold arrow)
const CustomBackIcon = () => (
    // Used Unicode solid Leftwards Arrow (←) for a clean, thick look
    <Text style={iconStyles.backArrow}>←</Text> 
);

// Custom Checkbox (Empty square <-> Tick square)
interface CustomCheckboxProps {
    isChecked: boolean;
}
const CustomCheckbox: React.FC<CustomCheckboxProps> = ({ isChecked }) => (
    <View 
        style={[
            iconStyles.checkbox, 
            isChecked ? iconStyles.checkboxChecked : iconStyles.checkboxUnchecked
        ]}
    >
        {isChecked && (
            <Text style={iconStyles.checkboxTick}>✓</Text>
        )}
    </View>
);


// --- Student List Item Component (Card Design) ---
interface StudentListItemProps {
  student: Student;
  isChecked: boolean;
  onToggle: (id: string) => void;
  serialNumber: number; 
}

const StudentListItem: React.FC<StudentListItemProps> = ({ student, isChecked, onToggle, serialNumber }) => (
  // The entire row is clickable (checkbox functionality)
  <TouchableOpacity 
    style={studentStyles.itemContainer} 
    onPress={() => onToggle(student.id)}
    activeOpacity={0.7}
  >
    {/* LEFT SIDE: Serial Number and Text */}
    <View style={studentStyles.leftContentWrapper}>
        {/* Serial Number */}
        <Text style={studentStyles.serialNumberText}>{serialNumber}.</Text>
        
        {/* Image Placeholder Circle */}
        <View style={studentStyles.imagePlaceholder} />

        <View style={studentStyles.textWrapper}>
            {/* Student Name */}
            <Text style={studentStyles.nameText}>{student.name}</Text>
            {/* Display Parent Label */}
            <Text style={studentStyles.parentLabelText}>{student.parentLabel}</Text>
        </View>
    </View>
    
    {/* RIGHT SIDE: Custom Checkbox */}
    <CustomCheckbox isChecked={isChecked} />
  </TouchableOpacity>
);
// -----------------------------------


const App = () => {
  // Initial batch is null, forcing user to select
  const [selectedBatch, setSelectedBatch] = useState<BatchValue>(null); 
  const [checkedStudents, setCheckedStudents] = useState<string[]>([]); 
  const [attendanceMessage, setAttendanceMessage] = useState<string | null>(null);
  const [isDropdownOpen, setIsDropdownOpen] = useState(false);

  // Function to handle batch selection from the custom dropdown
  const handleBatchSelection = (itemValue: BatchValue) => {
    setSelectedBatch(itemValue);
    setCheckedStudents([]); // Clear checklist when batch changes
    setAttendanceMessage(null); // Clear message
    setIsDropdownOpen(false); // Close dropdown on selection
  }

  // Function to toggle a student's checked state
  const toggleStudentCheck = (studentId: string) => {
    setCheckedStudents(prevChecked => 
      prevChecked.includes(studentId)
        ? prevChecked.filter(id => id !== studentId) // Uncheck
        : [...prevChecked, studentId] // Check
    );
    if (attendanceMessage) setAttendanceMessage(null);
  };
  
  // Memoized list of students: filters the list based on the selected batch
  const studentsToDisplay = useMemo(() => {
    if (selectedBatch === null) {
      return []; // Return empty list if no batch is selected
    }
    
    if (selectedBatch === 'afternoon') {
      // For the afternoon batch, remove the first two students (index 0 and 1).
      return ALL_STUDENTS.slice(2); 
    }
    
    // For morning batch or any other case, show all students
    return ALL_STUDENTS; 
    
  }, [selectedBatch]);

  // Handle the action for the "Mark Attendance" button
  const handleMarkAttendance = () => {
    const count = checkedStudents.length;
    
    setAttendanceMessage(`Attendance marked! ${count} student(s) marked as Present.`);
    
    const timer = setTimeout(() => {
        setAttendanceMessage(null);
    }, 5000); // 5 seconds
    
    return () => clearTimeout(timer);
  };

  
  // Helper to display selected batch name 
  const getBatchLabel = () => {
      switch (selectedBatch) {
          case 'morning': return 'Morning Batch';
          case 'afternoon': return 'Afternoon Batch';
          case null: return 'Select Batch'; // Label when nothing is selected
          default: return 'Select Batch';
      }
  };

  // Helper to get the current formatted date in DD/MM/YYYY format
  const formattedDate = useMemo(() => {
      const today = new Date();
      // Get day (DD) and pad with leading zero if necessary
      const day = String(today.getDate()).padStart(2, '0');
      // Get month (MM) - Date.getMonth() is 0-indexed, so add 1
      const month = String(today.getMonth() + 1).padStart(2, '0'); 
      // Get full year (YYYY)
      const year = today.getFullYear();
      
      return `${day}/${month}/${year}`;
  }, []);

  return (
    <View style={styles.container}>
      <StatusBar barStyle="light-content" backgroundColor="#4CAF50" />

      {/* 1. Green Header Area (with curved corners) */}
      <View style={styles.header}>
        {/* Left Side: Custom Back Button Icon */}
        <TouchableOpacity style={styles.backButton} activeOpacity={0.8} onPress={() => { /* Implement navigation/back logic here */ }}>
            <CustomBackIcon />
        </TouchableOpacity>
        
        {/* Title: Flows directly after the icon */}
        <Text style={styles.headerTitle}>Attendance</Text>
      </View>
      
      {/* Attendance Confirmation Message Box */}
      {attendanceMessage && (
        <View style={styles.messageBox}>
          <Text style={styles.messageText}>{attendanceMessage}</Text>
          <TouchableOpacity onPress={() => setAttendanceMessage(null)} style={styles.messageCloseButton}>
              <Text style={styles.messageCloseText}>X</Text>
          </TouchableOpacity>
        </View>
      )}

      {/* 2. Custom Batch Dropdown Box (Green Pill Shape) */}
      <View style={styles.batchBoxContainer}>
        <TouchableOpacity 
            style={styles.batchBox}
            onPress={() => setIsDropdownOpen(!isDropdownOpen)} 
            activeOpacity={0.8}
        >
          
          <View style={styles.dropdownHeaderRow}>
            {/* Display selected value */}
            <Text style={styles.dropdownHeading}>
                {getBatchLabel()}
            </Text>
            
            {/* Custom Dropdown Arrow Symbol - Thin, pointed arrow style (V) */}
            <Text 
              style={[
                  iconStyles.dropdownArrow, 
                  isDropdownOpen 
                    ? { transform: [{ rotate: '180deg' }, { translateY: 0 }] } // Rotate up when open
                    : { transform: [{ rotate: '0deg' }, { translateY: 0 }] }  // Point down when closed
              ]}
            >
              v 
            </Text>
          </View>
        </TouchableOpacity>
      </View>

      {/* MODAL OVERLAY: Displays when the dropdown is open */}
      {isDropdownOpen && (
          <TouchableOpacity 
            style={styles.modalOverlay} 
            activeOpacity={1}
            onPress={() => setIsDropdownOpen(false)} // Close modal when tapping outside
          >
            {/* Dropdown Content Card (Centered) */}
            <View style={styles.dropdownContent}>
                <Text style={styles.dropdownTitle}>Select Batch</Text>
                
                {/* Options List */}
                {/* Prevent TouchableOpacity press from bubbling up to the overlay */}
                <View onStartShouldSetResponder={() => true}> 
                    {['morning', 'afternoon'].map((batch) => (
                        <TouchableOpacity 
                            key={batch}
                            style={[
                                styles.dropdownItem, 
                                selectedBatch === batch && styles.selectedDropdownItem
                            ]} 
                            onPress={() => handleBatchSelection(batch as BatchValue)}
                            activeOpacity={0.7}
                        >
                            <Text style={styles.dropdownItemText}>
                                {batch === 'morning' ? 'Morning Batch' : 'Afternoon Batch'}
                            </Text>
                        </TouchableOpacity>
                    ))}
                </View>
            </View>
          </TouchableOpacity>
      )}


      {/* Date and Selected Count Bar - Only visible if a batch is selected */}
      {selectedBatch && (
        <View style={styles.dateAndCountContainer}>
            {/* Date Display on the left */}
            <Text style={styles.currentDateText}>{formattedDate}</Text>
            
            {/* Student Count Summary on the right */}
            <Text style={styles.selectedCountText}>
              Displaying {studentsToDisplay.length} Students | Selected ({checkedStudents.length})
            </Text>
        </View>
      )}
      
      {/* 3. Student Checklist (Fluid Height) - Only visible if a batch is selected */}
      {selectedBatch && (
        <View style={styles.checklistContainer}>
          {/* ScrollView for the student cards */}
          <ScrollView contentContainerStyle={styles.scrollViewContent}>
            {studentsToDisplay.map((student, index) => (
              <StudentListItem
                key={student.id}
                student={student}
                isChecked={checkedStudents.includes(student.id)}
                onToggle={toggleStudentCheck}
                serialNumber={index + 1} 
              />
            ))}
          </ScrollView>
        </View>
      )}
      
      {/* 4. Sticky Footer with "Mark Attendance" Button */}
      {/* Only show the footer if the dropdown is NOT open AND a batch is selected */}
      {!isDropdownOpen && selectedBatch && (
          <View style={styles.footerContainer}>
            <TouchableOpacity 
                style={styles.doneButton} 
                onPress={handleMarkAttendance} 
                activeOpacity={0.8}
            >
              <Text style={styles.doneButtonText}>Mark Attendance</Text>
            </TouchableOpacity>
          </View>
      )}
      
    </View>
  );
};


// --- Icon Styles (For Back Button and Checkbox) ---
const iconStyles = StyleSheet.create({
    // --- Custom Back Icon Styles (Bold Left Arrow) ---
    backArrow: {
        color: '#FFF',
        fontSize: 28, 
        fontWeight: '900', // Very bold
        lineHeight: 30, 
        // Adjusted for visual alignment with the "Attendance" title
        transform: [{ translateY: -1 }], 
    },
    
    // --- Custom Dropdown Arrow Styles (Thin, centered, precise pointer) ---
    dropdownArrow: {
        fontSize: 14, // Size that balances visibility and thinness
        color: '#FFF', 
        fontWeight: '900', // Making it black will render a thin, crisp line V
        lineHeight: 22, // Adjusted to vertically center the arrow within the box
        transform: [{ translateY: -2 }], // Fine-tuning vertical position
    },

    // --- Custom Checkbox Styles ---
    checkbox: {
        width: 24,
        height: 24,
        borderRadius: 4,
        justifyContent: 'center',
        alignItems: 'center',
    },
    checkboxUnchecked: {
        borderWidth: 2,
        borderColor: '#A0A0A0', // Gray outline
        backgroundColor: '#FFFFFF',
    },
    checkboxChecked: {
        backgroundColor: '#4CAF50', // Green background
        borderWidth: 2,
        borderColor: '#4CAF50', // Green border
    },
    checkboxTick: {
        color: '#FFFFFF', // White tick
        fontSize: 18, 
        lineHeight: 20, 
        fontWeight: 'bold',
        transform: [{ translateY: 1 }], 
    }
});


// --- Student List Item Card Styles ---
const studentStyles = StyleSheet.create({
  itemContainer: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    paddingVertical: 15,
    paddingHorizontal: 15,
    marginHorizontal: 1, 
    marginBottom: 10,
    backgroundColor: '#FFFFFF',
    borderRadius: 8, 
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 1 },
    shadowOpacity: 0.1,
    shadowRadius: 2,
    elevation: 2,
    borderWidth: 1,
    borderColor: '#F0F0F0',
    width: '100%',
  },
  leftContentWrapper: {
      flexDirection: 'row', 
      alignItems: 'center',
      flex: 1,
  },
  serialNumberText: {
      fontSize: 16,
      fontWeight: '600',
      color: '#444',
      width: 30, 
      textAlign: 'right',
      marginRight: 15,
  },
  imagePlaceholder: {
    width: 30, 
    height: 30,
    borderRadius: 15, 
    backgroundColor: '#E0E0E0', 
    borderWidth: 1,
    borderColor: '#CCC', 
    marginRight: 15, 
  },
  textWrapper: {
    flex: 1, 
  },
  nameText: {
    fontSize: 16,
    color: '#333',
    fontWeight: '600',
  },
  parentLabelText: {
    fontSize: 12,
    color: '#666',
    marginTop: 2,
    fontWeight: '400',
  }
});

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#F5F5F5', 
  },
  // --- 1. Header Styles (Fixed Green Bar with Curved Corners) ---
  header: {
    flexDirection: 'row',
    justifyContent: 'flex-start',
    alignItems: 'center',
    paddingTop: 45, 
    paddingHorizontal: 15,
    paddingBottom: 15,
    backgroundColor: '#4CAF50', 
    elevation: 4,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.2,
    shadowRadius: 4,
    borderBottomLeftRadius: 30, 
    borderBottomRightRadius: 30,
  },
  headerTitle: {
    fontSize: 20,
    fontWeight: 'bold',
    color: '#FFF',
  },
  backButton: {
    paddingRight: 15, 
    paddingLeft: 0, 
    justifyContent: 'center', 
    alignItems: 'center',
  },
  // --- Attendance Message Box ---
  messageBox: {
    flexDirection: 'row',
    alignItems: 'center',
    justifyContent: 'space-between',
    backgroundColor: '#D1E7DD', 
    padding: 15,
    marginHorizontal: 15,
    marginTop: 10,
    borderRadius: 8,
    borderWidth: 1,
    borderColor: '#A3CFBB',
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 1 },
    shadowOpacity: 0.1,
    shadowRadius: 1,
    elevation: 2,
    zIndex: 30, 
  },
  messageText: {
    fontSize: 14,
    color: '#0F5132',
    fontWeight: '500',
    flex: 1,
  },
  messageCloseButton: {
    marginLeft: 10,
    padding: 5,
  },
  messageCloseText: {
    fontSize: 16,
    color: '#0F5132',
    fontWeight: 'bold',
  },
  // --- 2. Custom Batch Dropdown Box Styles (Container for button) ---
  batchBoxContainer: {
    width: width * 0.9,
    alignSelf: 'center', 
    marginTop: 20,
    marginBottom: 10,
    zIndex: 1, // Keep button at z-index 1
  },
  // Style for the currently selected batch box (Green Pill Shape)
  batchBox: {
    minHeight: 50, 
    borderRadius: 25, // Rounded corners for pill shape
    paddingHorizontal: 20,
    backgroundColor: '#4CAF50', // Green background
    elevation: 4, 
    shadowColor: '#000', 
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.15,
    shadowRadius: 3,
    justifyContent: 'center',
    borderWidth: 1,
    borderColor: '#388E3C',
  },
  dropdownHeaderRow: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
  },
  dropdownHeading: {
    fontSize: 16,
    fontWeight: '600',
    color: '#FFF', // White text on green background
  },
  // dropdownArrow styles are now managed in iconStyles for clarity
  
  // --- MODAL/CENTERED DROPDOWN STYLES ---
  modalOverlay: {
    ...StyleSheet.absoluteFillObject, // Fill the entire screen
    backgroundColor: 'rgba(0, 0, 0, 0.4)', // Semi-transparent black backdrop
    justifyContent: 'center', // Center content vertically
    alignItems: 'center', // Center content horizontally
    zIndex: 50, // High zIndex to cover everything
  },
  dropdownContent: {
    width: width * 0.85, // Card width
    backgroundColor: '#FFFFFF',
    borderRadius: 15, 
    borderWidth: 1,
    borderColor: '#E0E0E0',
    elevation: 10, 
    overflow: 'hidden',
    paddingVertical: 10,
  },
  dropdownTitle: {
      fontSize: 18,
      fontWeight: 'bold',
      color: '#333',
      paddingHorizontal: 15,
      paddingBottom: 10,
      borderBottomWidth: 1,
      borderBottomColor: '#EEE',
      marginBottom: 5,
  },
  dropdownItem: {
    padding: 15,
  },
  selectedDropdownItem: {
      backgroundColor: '#F0F0F0', // Slight gray background for selected item
  },
  dropdownItemText: {
    fontSize: 16,
    color: '#333',
  },
  // --- New Date and Count Container ---
  dateAndCountContainer: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    width: width * 0.9,
    alignSelf: 'center',
    paddingHorizontal: 5,
    marginBottom: 10,
    marginTop: 0, 
  },
  currentDateText: {
    fontSize: 14,
    color: '#666', 
    fontWeight: '500',
  },
  selectedCountText: {
    fontSize: 14,
    color: '#4CAF50', 
    fontWeight: '500',
  },
  // --- 3. Checklist Container Styles ---
  checklistContainer: {
    flex: 1, 
    paddingHorizontal: 15,
    paddingTop: 5,
  },
  scrollViewContent: {
    paddingBottom: 15, 
  },
  // --- 4. Footer Styles ---
  footerContainer: {
    paddingHorizontal: 20,
    paddingVertical: 15,
    backgroundColor: '#FFF',
    borderTopLeftRadius: 25, 
    borderTopRightRadius: 25,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: -2 },
    shadowOpacity: 0.1,
    shadowRadius: 5,
    elevation: 10,
  },
  doneButton: {
    backgroundColor: '#388E3C', 
    padding: 15,
    borderRadius: 10,
    alignItems: 'center',
  },
  doneButtonText: {
    color: '#FFF',
    fontSize: 18,
    fontWeight: 'bold',
  },
});

export default App;