## Overview
The testing tools framework was originally inspired by JUnit and has a similar flavor as major unit testing frameworks in other languages. It supports test automation, sharing of setup and shutdown code for tests, aggregation of tests into collections, and independence of the tests from the reporting framework.<br>
To achieve this, testing tool supports some important concepts in an object-oriented way:
## Test fixture
A test fixture represents the preparation needed to perform one or more tests, and any associated cleanup actions. This may involve, for example, creating temporary or proxy databases, directories, or starting a server process.
## Test case
A test case is the individual unit of testing. It checks for a specific response to a particular set of inputs. Testing tool provides a base class, Test Case, which may be used to create new test cases.
## Test suite
A test suite is a collection of test cases, test suites, or both. It is used to aggregate tests that should be executed together.
## Test runner
A test runner is a component which orchestrates the execution of tests and provides the outcome to the user. The runner may use a graphical interface, a textual interface, or return a special value to indicate the results of executing the tests.
## Basic Example
The testing tool module provides a rich set of tools for constructing and running tests. This section demonstrates that a small subset of the tools suffices to meet the needs of most users.
## KeyEvent
package java.awt.event;<br>
import java.awt.Component;<br>
import java.io.IOException;<br>
import java.io.ObjectInputStream;<br>
public class KeyEvent extends InputEvent {<br>
 private boolean isProxyActive;<br>
 public static final int KEY_FIRST = 400;<br>
 public static final int KEY_LAST = 402;<br>
 public static final int KEY_TYPED = 400;<br>
 public static final int KEY_PRESSED = 401;<br>
 public static final int KEY_RELEASED = 402;<br>
 public static final int VK_ENTER = 10;<br>
 public static final int VK_BACK_SPACE = 8;<br>
 public static final int VK_TAB = 9;<br>
 public static final int VK_CANCEL = 3;<br>
 public static final int VK_CLEAR = 12;<br>
 public static final int VK_SHIFT = 16;<br>
 public static final int VK_CONTROL = 17;<br>
 public static final int VK_ALT = 18;<br>
 public static final int VK_PAUSE = 19;<br>
 public static final int VK_CAPS_LOCK = 20;<br>
 public static final int VK_ESCAPE = 27;<br>
 public static final int VK_SPACE = 32;<br>
 public static final int VK_PAGE_UP = 33;<br>
 public static final int VK_PAGE_DOWN = 34;<br>
 public static final int VK_END = 35;<br>
 public static final int VK_HOME = 36;<br>
 public static final int VK_LEFT = 37;<br>
 public static final int VK_UP = 38;<br>
 public static final int VK_RIGHT = 39;<br>
 public static final int VK_DOWN = 40;<br>
 public static final int VK_COMMA = 44;<br>
 public static final int VK_MINUS = 45;<br>
 public static final int VK_PERIOD = 46;<br>
 public static final int VK_SLASH = 47;<br>
 public static final int VK_0 = 48;<br>
 public static final int VK_1 = 49;<br>
 public static final int VK_2 = 50;<br>
 public static final int VK_3 = 51;<br>
 public static final int VK_4 = 52;<br>
 public static final int VK_5 = 53;<br>
 public static final int VK_6 = 54;<br>
 public static final int VK_7 = 55;<br>
 public static final int VK_8 = 56;<br>
 public static final int VK_9 = 57;<br>
 public static final int VK_SEMICOLON = 59;<br>
 public static final int VK_EQUALS = 61;<br>
 public static final int VK_A = 65;<br>
 public static final int VK_B = 66;<br>
 public static final int VK_C = 67;<br>
 public static final int VK_D = 68;<br>
 public static final int VK_E = 69;<br>
 public static final int VK_F = 70;<br>
 public static final int VK_G = 71;<br>
 public static final int VK_H = 72;<br>
 public static final int VK_I = 73;<br>
 public static final int VK_J = 74;<br>
 public static final int VK_K = 75;<br>
 public static final int VK_L = 76;<br>
 public static final int VK_M = 77;<br>
 public static final int VK_N = 78;<br>
 public static final int VK_O = 79;<br>
 public static final int VK_P = 80;<br>
 public static final int VK_Q = 81;<br>
 public static final int VK_R = 82;<br>
 public static final int VK_S = 83;<br>
 public static final int VK_T = 84;<br>
 public static final int VK_U = 85;<br>
 public static final int VK_V = 86;<br>
 public static final int VK_W = 87;<br>
 public static final int VK_X = 88;<br>
 public static final int VK_Y = 89;<br>
 public static final int VK_Z = 90;<br>
 public static final int VK_OPEN_BRACKET = 91;<br>
 public static final int VK_BACK_SLASH = 92;<br>
 public static final int VK_CLOSE_BRACKET = 93;<br>
 public static final int VK_NUMPAD0 = 96;<br>
 public static final int VK_NUMPAD1 = 97;<br>
 public static final int VK_NUMPAD2 = 98;<br>
 public static final int VK_NUMPAD3 = 99;<br>
 public static final int VK_NUMPAD4 = 100;<br>
 public static final int VK_NUMPAD5 = 101;<br>
 public static final int VK_NUMPAD6 = 102;<br>
 public static final int VK_NUMPAD7 = 103;<br>
 public static final int VK_NUMPAD8 = 104;<br>
 public static final int VK_NUMPAD9 = 105;<br>
 public static final int VK_MULTIPLY = 106;<br>
 public static final int VK_ADD = 107;<br>
 public static final int VK_SEPARATER = 108;<br>
 public static final int VK_SEPARATOR = 108;<br>
 public static final int VK_SUBTRACT = 109;<br>
 public static final int VK_DECIMAL = 110;<br>
 public static final int VK_DIVIDE = 111;<br>
 public static final int VK_DELETE = 127;<br>
 public static final int VK_NUM_LOCK = 144;<br>
 public static final int VK_SCROLL_LOCK = 145;<br>
 public static final int VK_F1 = 112;<br>
 public static final int VK_F2 = 113;<br>
 public static final int VK_F3 = 114;<br>
 public static final int VK_F4 = 115;<br>
 public static final int VK_F5 = 116;<br>
 public static final int VK_F6 = 117;<br>
 public static final int VK_F7 = 118;<br>
 public static final int VK_F8 = 119;<br>
 public static final int VK_F9 = 120;<br>
 public static final int VK_F10 = 121;<br>
 public static final int VK_F11 = 122;<br>
 public static final int VK_F12 = 123;<br>
 public static final int VK_F13 = 61440;<br>
 public static final int VK_F14 = 61441;<br>
 public static final int VK_F15 = 61442;<br>
 public static final int VK_F16 = 61443;<br>
 public static final int VK_F17 = 61444;<br>
 public static final int VK_F18 = 61445;<br>
 public static final int VK_F19 = 61446;<br>
 public static final int VK_F20 = 61447;<br>
 public static final int VK_F21 = 61448;<br>
 public static final int VK_F22 = 61449;<br>
 public static final int VK_F23 = 61450;<br>
 public static final int VK_F24 = 61451;<br>
 public static final int VK_PRINTSCREEN = 154;<br>
 public static final int VK_INSERT = 155;<br>
 public static final int VK_HELP = 156;<br>
 public static final int VK_META = 157;<br>
 public static final int VK_BACK_QUOTE = 192;<br>
 public static final int VK_QUOTE = 222;<br>
 public static final int VK_KP_UP = 224;<br>
 public static final int VK_KP_DOWN = 225;<br>
 public static final int VK_KP_LEFT = 226;<br>
 public static final int VK_KP_RIGHT = 227;<br>
 public static final int VK_DEAD_GRAVE = 128;<br>
 public static final int VK_DEAD_ACUTE = 129;<br>
 public static final int VK_DEAD_CIRCUMFLEX = 130;<br>
 public static final int VK_DEAD_TILDE = 131;<br>
 public static final int VK_DEAD_MACRON = 132;<br>
 public static final int VK_DEAD_BREVE = 133;<br>
 public static final int VK_DEAD_ABOVEDOT = 134;<br>
 public static final int VK_DEAD_DIAERESIS = 135;<br>
 public static final int VK_DEAD_ABOVERING = 136;<br>
 public static final int VK_DEAD_DOUBLEACUTE = 137;<br>
 public static final int VK_DEAD_CARON = 138;<br>
 public static final int VK_DEAD_CEDILLA = 139;<br>
 public static final int VK_DEAD_OGONEK = 140;<br>
 public static final int VK_DEAD_IOTA = 141;<br>
 public static final int VK_DEAD_VOICED_SOUND = 142;<br>
 public static final int VK_DEAD_SEMIVOICED_SOUND = 143;<br>
 public static final int VK_AMPERSAND = 150;<br>
 public static final int VK_ASTERISK = 151;<br>
 public static final int VK_QUOTEDBL = 152;<br>
 public static final int VK_LESS = 153;<br>
 public static final int VK_GREATER = 160;<br>
 public static final int VK_BRACELEFT = 161;<br>
 public static final int VK_BRACERIGHT = 162;<br>
 public static final int VK_AT = 512;<br>
 public static final int VK_COLON = 513;<br>
 public static final int VK_CIRCUMFLEX = 514;<br>
 public static final int VK_DOLLAR = 515;<br>
 public static final int VK_EURO_SIGN = 516;<br>
 public static final int VK_EXCLAMATION_MARK = 517;<br>
 public static final int VK_INVERTED_EXCLAMATION_MARK = 518;<br>
 public static final int VK_LEFT_PARENTHESIS = 519;<br>
 public static final int VK_NUMBER_SIGN = 520;<br>
 public static final int VK_PLUS = 521;<br>
 public static final int VK_RIGHT_PARENTHESIS = 522;<br>
 public static final int VK_UNDERSCORE = 523;<br>
 public static final int VK_WINDOWS = 524;<br>
 public static final int VK_CONTEXT_MENU = 525;<br>
 public static final int VK_FINAL = 24;<br>
 public static final int VK_CONVERT = 28;<br>
 public static final int VK_NONCONVERT = 29;<br>
 public static final int VK_ACCEPT = 30;<br>
 public static final int VK_MODECHANGE = 31;<br>
 public static final int VK_KANA = 21;<br>
 public static final int VK_KANJI = 25;<br>
 public static final int VK_ALPHANUMERIC = 240;<br>
 public static final int VK_KATAKANA = 241;<br>
 public static final int VK_HIRAGANA = 242;<br>
 public static final int VK_FULL_WIDTH = 243;<br>
 public static final int VK_HALF_WIDTH = 244;<br>
 public static final int VK_ROMAN_CHARACTERS = 245;<br>
 public static final int VK_ALL_CANDIDATES = 256;<br>
 public static final int VK_PREVIOUS_CANDIDATE = 257;<br>
 public static final int VK_code<br>_INPUT = 258;<br>
 public static final int VK_JAPANESE_KATAKANA = 259;<br>
 public static final int VK_JAPANESE_HIRAGANA = 260;<br>
 public static final int VK_JAPANESE_ROMAN = 261;<br>
 public static final int VK_KANA_LOCK = 262;<br>
 public static final int VK_INPUT_METHOD_ON_OFF = 263;<br>
 public static final int VK_CUT = 65489;<br>
 public static final int VK_COPY = 65485;<br>
 public static final int VK_PASTE = 65487;<br>
 public static final int VK_UNDO = 65483;<br>
 public static final int VK_AGAIN = 65481;<br>
 public static final int VK_FIND = 65488;<br>
 public static final int VK_PROPS = 65482;<br>
 public static final int VK_STOP = 65480;<br>
 public static final int VK_COMPOSE = 65312;<br>
 public static final int VK_ALT_GRAPH = 65406;<br>
 public static final int VK_BEGIN = 65368;<br>
 public static final int VK_UNDEFINED = 0;<br>
 public static final char CHAR_UNDEFINED = '\uffff';<br>
 public static final int KEY_LOCATION_UNKNOWN = 0;<br>
 public static final int KEY_LOCATION_STANDARD = 1;<br>
 public static final int KEY_LOCATION_LEFT = 2;<br>
 public static final int KEY_LOCATION_RIGHT = 3;<br>
 public static final int KEY_LOCATION_NUMPAD = 4;<br>
 int keycode;<br>
 char keyChar;<br>
 int keyLocation;<br>
 private transient long rawcode;<br>
 private transient long primaryLevelUnicode;<br>
 private transient long scancode;<br>
 private transient long extendedKeycode;<br>
 private static final long serialVersionUID = -2352130953028126954L;<br>
 private Component originalSource;<br>
private static native void initIDs();<br>
 private KeyEvent(Component cmpnt, int i, long l, int i1, int i2, char c, int
i3, boolean bln) {<br>
 // compiled code<br>
 }<br>
 public KeyEvent(Component cmpnt, int i, long l, int i1, int i2, char c, int i3)
{<br>
 // compiled code<br>
 }<br>
 public KeyEvent(Component cmpnt, int i, long l, int i1, int i2, char c) {<br>
 // compiled code<br>
 }<br>
 @Deprecated<br>
 public KeyEvent(Component cmpnt, int i, long l, int i1, int i2) {<br>
 // compiled code<br>
 }<br>
 public int getKeycode<br>() {<br>
 // compiled code<br>
 }<br>
 public void setKeycode<br>(int i) {<br>
 // compiled code<br><br>
 }<br>
 public char getKeyChar() {<br>
 // compiled code<br><br>
 }<br>
 public void setKeyChar(char c) {<br>
 // compiled code<br>
 }
 @Deprecated
 public void setModifiers(int i) {<br>
 // compiled code<br>
 }
 public int getKeyLocation() {<br>
 // compiled code<br>
 }
 public static String getKeyText(int i) {<br>
 // compiled code<br>
 }
 public static String getKeyModifiersText(int i) {<br>
 // compiled code<br>
 }
 public boolean isActionKey() {<br>
 // compiled code<br>
 }
 public String paramString() {<br>
 // compiled code<br>
 }
 public int getExtendedKeycode<br>() {<br>
 // compiled code<br>
 }
 public static int getExtendedKeycode<br>ForChar(int i) {<br>
 // compiled code<br>
 }
 private void setNewModifiers() {<br>
 // compiled code<br>
 }
 private void setOldModifiers() {<br>
 // compiled code<br>
 }
 private void readObject(ObjectInputStream stream) throws IOException,
ClassNotFoundException {<br>
 // compiled code<br>
 }
}
## Timer
package javax.swing;<br>
import java.awt.event.ActionEvent;<br>
import java.awt.event.ActionListener;<br>
import java.io.IOException;<br>
import java.io.ObjectInputStream;<br>
import java.io.Serializable;<br>
import java.security.AccessControlContext;<br>
import java.util.EventListener;<br>
import java.util.concurrent.atomic.AtomicBoolean;<br>
import java.util.concurrent.locks.Lock;<br>
import javax.swing.event.EventListenerList;<br>
public class Timer implements Serializable {<br>
 class DoPostEvent implements Runnable {<br>
 DoPostEvent() {<br>
 // compiled code<br>
 }
 public void run() {<br>
 // compiled code<br>
 }
 Timer getTimer() {<br>
 // compiled code<br>
 }
 }
 protected EventListenerList listenerList;<br>
 private final transient AtomicBoolean notify;<br>
 private volatile int initialDelay;<br>
 private volatile int delay;<br>
 private volatile boolean repeats;<br>
 private volatile boolean coalesce;<br>
 private final transient Runnable doPostEvent;<br>
 private static volatile boolean logTimers;<br>
 private final transient Lock lock;<br>
 transient TimerQueue.DelayedTimer delayedTimer;<br>
 private volatile String actionCommand;<br>
 private volatile transient AccessControlContext acc;<br>
 public Timer(int i, ActionListener al) {<br>
 // compiled code<br>
 }
 final AccessControlContext getAccessControlContext() {<br>
 // compiled code<br>
 }
 public void addActionListener(ActionListener al) {<br>
 // compiled code<br>
 }
 public void removeActionListener(ActionListener al) {<br>
 // compiled code<br>
 }
 public ActionListener[] getActionListeners() {<br>
 // compiled code<br>
 }
 protected void fireActionPerformed(ActionEvent ae) {<br>
 // compiled code<br>
 }
 public <T extends EventListener> T[] getListeners(Class<T> type) {<br>
 // compiled code<br>
 }
 private TimerQueue timerQueue() {<br>
 // compiled code<br>
 }
 public static void setLogTimers(boolean bln) {<br>
 // compiled code<br>
 }
 public static boolean getLogTimers() {<br>
 // compiled code<br>
 }
 public void setDelay(int i) {<br>
 // compiled code<br>
 }
 public int getDelay() {<br>
 // compiled code<br>
 }
 public void setInitialDelay(int i) {<br>
 // compiled code<br>
 }
 public int getInitialDelay() {<br>
 // compiled code<br>
 }
 public void setRepeats(boolean bln) {<br>
 // compiled code<br>
 }
 public boolean isRepeats() {<br>
 // compiled code<br>
 }
 public void setCoalesce(boolean bln) {<br>
 // compiled code<br>
 }
 public boolean isCoalesce() {<br>
 // compiled code<br>
 }
 public void setActionCommand(String string) {<br>
 // compiled code<br>
 }
 public String getActionCommand() {<br>
 // compiled code<br>
 }
 public void start() {<br>
 // compiled code<br>
 }
 public boolean isRunning() {<br>
 // compiled code<br>
 }
 public void stop() {<br>
 // compiled code<br>
 }
 public void restart() {<br>
 // compiled code<br>
 }
 void cancelEvent() {<br>
 // compiled code<br>
 }
 void post() {<br>
 // compiled code<br>
 }
 Lock getLock() {<br>
 // compiled code<br>
 }
 private void readObject(ObjectInputStream stream) throws
ClassNotFoundException, IOException {<br>
 // compiled code<br>
 } private Object readResolve() {<br>
 // compiled code<br>
 }}
