<template>
  <div class="mobile-app-container">
    <header class="app-header">
      <div class="header-content">
        <h1>좌석 배치 </h1>
        <button @click="openStudentModal" class="btn-setup">
          명단 설정 <span class="count">({{ activeStudentsCount }}명)</span>
        </button>
      </div>
      
      <div class="status-card" :class="{ 'status-ok': canAssign }">
        <div class="status-row">
          <div class="stat">학생 <b>{{ activeStudentsCount }}</b></div>
          <div class="stat-divider"></div>
          <div class="stat">좌석 <b>{{ activeSeatsCount }}</b></div>
          <div class="stat-divider"></div>
          <div class="stat">고정 <b>{{ fixedGroupNames.length }}</b></div>
        </div>
        
        <div class="status-msg-area">
          <div v-if="activeStudentsCount !== activeSeatsCount" class="msg err">
            학생과 좌석 수를 일치시켜 주세요.
          </div>
          <div v-else-if="fixedGroupNames.length > fixedGroupSeats.length" class="msg err">
            고정석(주황색) 칸을 더 지정해 주세요.
          </div>
          <div v-else-if="activeStudentsCount > 0" class="msg success">
            모든 준비 완료! 배치가 가능합니다.
          </div>
          <div v-else class="msg info">
            상단 버튼을 눌러 명단을 입력해 주세요.
          </div>
        </div>
      </div>
    </header>

    <main class="content-wrapper">
      <section class="app-section" v-if="processedNames.length > 0">
        <h2 class="section-title">1. 고정석 학생 및 위치 지정</h2>
        <div class="scroll-container custom-scroll">
          <div class="name-chip-grid">
            <div 
              v-for="person in availableNames" 
              :key="person.original" 
              class="name-chip" 
              :class="{ 'selected': selectedName === person.original }"
              @click="handleNameSelection(person.original)"
            >
              {{ person.shortName }}
            </div>
          </div>
        </div>
        
        <div class="fixed-basket" @click="handleTargetClick">
          <div v-if="fixedGroupNames.length === 0" class="basket-hint">
            학생 선택 후 <b>여기 터치</b>하여 고정석 등록
          </div>
          <div class="tag-group">
            <span v-for="person in sortedFixedGroup" :key="person.original" class="fixed-tag">
              {{ person.shortName }}
              <button class="tag-remove" @click.stop="removeFromGroup(person.original)">×</button>
            </span>
          </div>
        </div>
      </section>

      <section class="app-section">
        <h2 class="section-title">2. 좌석 설정 (터치: 고정석 / ×: 제외)</h2>
        <div class="desk-label">교 탁 </div>
        <div class="seat-grid">
          <div 
            v-for="i in 25" :key="i" 
            class="seat-item" 
            :class="{ 
              'is-fixed': fixedGroupSeats.includes(i), 
              'is-disabled': disabledSeats.includes(i),
              'is-occupied': finalGrid[i-1]
            }"
            @click="handleSeatClick(i)"
          >
            <span class="seat-num">{{ i }}</span>
            <button v-if="disabledSeats.includes(i)" class="action-bubble restore" @click.stop="restoreSeat(i)">+</button>
            <button v-else class="action-bubble delete" @click.stop="deleteSeat(i)">×</button>

            <div class="seat-content">
              <span v-if="disabledSeats.includes(i)" class="icon-disabled">🚫</span>
              <span v-else-if="finalGrid[i-1]" class="student-name-main">{{ getShortName(finalGrid[i-1]) }}</span>
              <span v-else-if="fixedGroupSeats.includes(i)" class="label-fixed">고정석</span>
              <span v-else class="label-random">랜덤</span>
            </div>
          </div>
        </div>
      </section>

      <div class="action-controls">
        <button @click="assignSeats" class="btn-primary" :disabled="!canAssign">
          좌석 무작위 배치 시작
        </button>
        <div class="btn-group-row">
          <button @click="saveImage('teacher')" class="btn-secondary teacher" :disabled="!isArranged">학생용 저장</button>
          <button @click="saveImage('student')" class="btn-secondary student" :disabled="!isArranged">교사용 저장</button>
        </div>
        <button @click="resetFullLayout" class="btn-text-danger">전체 초기화 (좌석 설정 포함)</button>
      </div>
    </main>

    <div v-if="isModalOpen" class="modal-backdrop" @click.self="closeStudentModal">
      <div class="modal-view">
        <div class="modal-header">
          <div class="modal-tabs">
            <button @click="modalTab = 'grid'" :class="{active: modalTab === 'grid'}">개별 수정</button>
            <button @click="modalTab = 'list'" :class="{active: modalTab === 'list'}">리스트 붙여넣기</button>
          </div>
          <button class="modal-close" @click="closeStudentModal">×</button>
        </div>

        <div class="modal-body custom-scroll">
          <div v-if="modalTab === 'grid'" class="grid-input-form">
            <div v-for="(student, index) in userStudents" :key="index" class="input-cell">
              <span class="cell-no">{{ student.id }}</span>
              <input type="text" v-model="student.name" placeholder="..." class="cell-input">
            </div>
          </div>

          <div v-if="modalTab === 'list'" class="bulk-input-form">
            <p class="form-hint">이름을 줄바꿈이나 쉼표로 구분하여 입력하세요.</p>
            <textarea v-model="bulkInput" placeholder="강건우&#10;김철수&#10;이영희..." class="bulk-textarea"></textarea>
            <button @click="importFromBulk" class="btn-bulk-import">명단 업데이트</button>
          </div>
        </div>

        <div class="modal-footer">
          <button @click="clearAllStudents" class="btn-modal-sub">명단 전체삭제</button>
          <button @click="saveAndSync" class="btn-modal-main">저장 및 닫기</button>
        </div>
      </div>
    </div>

    <div style="display:none">
      <div id="capture-area" class="capture-layout">
        <h2 class="cap-title">좌석 배치표</h2>
        <div v-if="captureMode !== 'student'" class="cap-desk">교 탁</div>
        <div class="cap-grid-layout">
          <div v-for="idx in captureIndices" :key="idx" class="cap-cell" :class="{ 'cap-disabled': disabledSeats.includes(idx) }">
            <span class="cap-no">{{ idx }}</span>
            <div v-if="!disabledSeats.includes(idx)" class="cap-name">{{ getDisplayName(finalGrid[idx-1]) }}</div>
            <div v-else>🚫</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, nextTick } from 'vue';
import html2canvas from 'html2canvas';

// --- 기본 상태 관리 ---
const STORAGE_KEY = 'yeouido_3_6_seats';
const userStudents = ref(Array.from({ length: 25 }, (_, i) => ({ id: i + 1, name: '' })));
const isModalOpen = ref(false);
const modalTab = ref('grid');
const bulkInput = ref('');

const disabledSeats = ref([]); 
const fixedGroupNames = ref([]); 
const fixedGroupSeats = ref([]); 
const finalGrid = ref(Array(25).fill(null));
const selectedName = ref(null);
const captureMode = ref('teacher');

// --- 데이터 영속성 (LocalStorage) ---
onMounted(() => {
  const saved = localStorage.getItem(STORAGE_KEY);
  if (saved) {
    try { userStudents.value = JSON.parse(saved); } catch (e) { console.error("Data Load Error", e); }
  }
});

// --- 반응형 계산 속성 ---
const activeStudentsCount = computed(() => userStudents.value.filter(s => s.name.trim() !== '').length);
const activeSeatsCount = computed(() => 25 - disabledSeats.value.length);
const canAssign = computed(() => {
  return activeStudentsCount.value > 0 && 
         activeStudentsCount.value === activeSeatsCount.value && 
         fixedGroupNames.value.length <= fixedGroupSeats.value.length;
});
const isArranged = computed(() => finalGrid.value.some(n => n !== null));

const processedNames = computed(() => {
  return userStudents.value
    .filter(s => s.name.trim() !== '')
    .map(s => ({ id: s.id, original: s.name.trim(), shortName: s.name.trim(), displayName: `${s.id}. ${s.name.trim()}` }));
});

const availableNames = computed(() => processedNames.value.filter(p => !fixedGroupNames.value.includes(p.original)));
const sortedFixedGroup = computed(() => processedNames.value.filter(p => fixedGroupNames.value.includes(p.original)));
const captureIndices = computed(() => captureMode.value === 'teacher' ? Array.from({length: 25}, (_, i) => i+1) : Array.from({length: 25}, (_, i) => 25-i));

// --- 좌석 및 배치 로직 ---
const handleSeatClick = (num) => {
  if (disabledSeats.value.includes(num)) return;
  if (fixedGroupSeats.value.includes(num)) fixedGroupSeats.value = fixedGroupSeats.value.filter(s => s !== num);
  else fixedGroupSeats.value.push(num);
  finalGrid.value = Array(25).fill(null);
};

const deleteSeat = (num) => {
  fixedGroupSeats.value = fixedGroupSeats.value.filter(s => s !== num);
  if (!disabledSeats.value.includes(num)) disabledSeats.value.push(num);
  finalGrid.value = Array(25).fill(null);
};

const restoreSeat = (num) => {
  disabledSeats.value = disabledSeats.value.filter(s => s !== num);
  finalGrid.value = Array(25).fill(null);
};

const resetFullLayout = () => {
  if (confirm("좌석 설정(비활성 및 고정석)을 모두 초기화할까요? 명단은 유지됩니다.")) {
    finalGrid.value = Array(25).fill(null);
    disabledSeats.value = [];
    fixedGroupSeats.value = [];
    fixedGroupNames.value = [];
    selectedName.value = null;
  }
};

const assignSeats = () => {
  if (!canAssign.value) return;
  let result = Array(25).fill(null);
  
  // 1. 고정석 랜덤 배치
  const namesToFix = [...fixedGroupNames.value].sort(() => Math.random() - 0.5);
  const seatsToFix = [...fixedGroupSeats.value].sort(() => Math.random() - 0.5);
  namesToFix.forEach((name, i) => { result[seatsToFix[i] - 1] = name; });

  // 2. 일반석 랜덤 배치
  const pool = processedNames.value.map(p => p.original).filter(n => !result.includes(n)).sort(() => Math.random() - 0.5);
  let availIndices = [];
  for (let i = 1; i <= 25; i++) {
    if (!disabledSeats.value.includes(i) && result[i-1] === null) availIndices.push(i - 1);
  }
  availIndices.sort(() => Math.random() - 0.5);
  pool.forEach((name, i) => { result[availIndices[i]] = name; });
  
  finalGrid.value = result;
};

// --- 명단 관리 ---
const openStudentModal = () => isModalOpen.value = true;
const closeStudentModal = () => isModalOpen.value = false;
const handleNameSelection = (name) => selectedName.value = selectedName.value === name ? null : name;
const handleTargetClick = () => { if (selectedName.value) { fixedGroupNames.value.push(selectedName.value); selectedName.value = null; } };
const removeFromGroup = (name) => { fixedGroupNames.value = fixedGroupNames.value.filter(n => n !== name); };
const getShortName = (name) => processedNames.value.find(p => p.original === name)?.shortName || "";
const getDisplayName = (name) => processedNames.value.find(p => p.original === name)?.displayName || "";

const importFromBulk = () => {
  const names = bulkInput.value.split(/[\n,]+/).map(n => n.trim()).filter(n => n !== '');
  userStudents.value = Array.from({ length: 25 }, (_, i) => ({ id: i + 1, name: names[i] || '' }));
  modalTab.value = 'grid';
  alert(`${names.length}명의 명단이 적용되었습니다.`);
};

const saveAndSync = () => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(userStudents.value));
  finalGrid.value = Array(25).fill(null);
  closeStudentModal();
};

const clearAllStudents = () => {
  if (confirm("저장된 모든 명단을 삭제할까요?")) {
    userStudents.value = Array.from({ length: 25 }, (_, i) => ({ id: i + 1, name: '' }));
    localStorage.removeItem(STORAGE_KEY);
  }
};

const saveImage = async (mode) => {
  captureMode.value = mode;
  await nextTick();
  const element = document.getElementById('capture-area');
  const parent = element.parentElement;
  parent.style.display = 'block';
  const canvas = await html2canvas(element, { scale: 2, useCORS: true });
  parent.style.display = 'none';
  const link = document.createElement('a');
  link.download = `좌석배치표_${mode === 'teacher' ? '학생용' : '교사용'}.png`;
  link.href = canvas.toDataURL('image/png');
  link.click();
};
</script>

<style scoped>
/* --------------------------------------------------
   모바일 & 태블릿 통합 레이아웃 (반응형)
-------------------------------------------------- */

.mobile-app-container {
  max-width: 650px;
  margin: 0 auto;
  background: #f4f7fa;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  padding-bottom: env(safe-area-inset-bottom, 20px);
  font-family: -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Malgun Gothic", sans-serif;
  color: #2d3436;
}

/* --- 헤더 & 상태바 --- */
.app-header {
  background: #fff;
  padding: 16px 20px;
  border-bottom: 1px solid #dfe6e9;
  position: sticky;
  top: 0;
  z-index: 100;
}
.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}
h1 { font-size: 1.1rem; font-weight: 800; margin: 0; color: #4834d4; }
.version { font-size: 0.7rem; color: #b2bec3; margin-left: 4px; }

.btn-setup {
  background: #4834d4;
  color: #fff;
  border: none;
  padding: 8px 14px;
  border-radius: 10px;
  font-weight: bold;
  font-size: 0.85rem;
  box-shadow: 0 4px 6px rgba(72, 52, 212, 0.2);
}

.status-card {
  background: #f9fbfd;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  padding: 12px;
}
.status-card.status-ok { border-left: 4px solid #00b894; background: #f0fff4; }
.status-row { display: flex; justify-content: space-around; align-items: center; margin-bottom: 6px; }
.stat { font-size: 0.8rem; color: #636e72; }
.stat b { color: #2d3436; font-size: 0.95rem; }
.stat-divider { width: 1px; height: 12px; background: #dfe6e9; }
.status-msg-area { text-align: center; font-size: 0.8rem; font-weight: bold; }
.err { color: #d63031; }
.success { color: #00b894; }
.info { color: #0984e3; }

/* --- 메인 콘텐츠 --- */
.content-wrapper { padding: 16px; flex: 1; }
.app-section {
  background: #fff;
  border-radius: 16px;
  padding: 16px;
  margin-bottom: 16px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.05);
}
.section-title { font-size: 0.9rem; font-weight: 700; color: #636e72; margin: 0 0 12px 0; }

/* 명단 선택 영역 */
.scroll-container { max-height: 140px; overflow-y: auto; padding: 2px; }
.name-chip-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(75px, 1fr)); gap: 8px; }
.name-chip {
  background: #f1f2f6;
  border: 1px solid #dfe4ea;
  padding: 10px 4px;
  border-radius: 10px;
  text-align: center;
  font-size: 0.85rem;
  font-weight: 600;
  transition: all 0.2s;
  cursor: pointer;
  -webkit-tap-highlight-color: transparent;
}
.name-chip.selected { background: #4834d4; color: #fff; border-color: #4834d4; transform: translateY(-2px); }

.fixed-basket {
  margin-top: 12px;
  min-height: 52px;
  border: 2px dashed #4834d4;
  border-radius: 12px;
  padding: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
}
.basket-hint { font-size: 0.75rem; color: #4834d4; }
.tag-group { display: flex; flex-wrap: wrap; gap: 6px; }
.fixed-tag {
  background: #4834d4;
  color: #fff;
  padding: 4px 8px;
  border-radius: 6px;
  font-size: 0.75rem;
  display: flex;
  align-items: center;
}
.tag-remove { background: transparent; border: none; color: #fff; margin-left: 4px; font-size: 1rem; cursor: pointer; }

/* 좌석 배치도 영역 */
.desk-label { background: #2d3436; color: #fff; text-align: center; padding: 10px; border-radius: 10px; margin-bottom: 16px; font-weight: bold; font-size: 0.85rem; }
.seat-grid { display: grid; grid-template-columns: repeat(5, 1fr); gap: 10px; }
.seat-item {
  aspect-ratio: 1;
  background: #fff;
  border: 1px solid #dfe6e9;
  border-radius: 12px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  position: relative;
  cursor: pointer;
  transition: transform 0.1s;
}
.seat-item:active { transform: scale(0.95); }
.seat-item.is-fixed { border: 3px solid #f0932b; background: #fffaf3; }
.seat-item.is-disabled { background: #dfe6e9; border: none; opacity: 0.6; }

.seat-num { position: absolute; top: 4px; left: 6px; font-size: 0.6rem; color: #b2bec3; }
.action-bubble {
  position: absolute; top: -6px; right: -6px; width: 22px; height: 22px; border-radius: 50%;
  border: none; color: #fff; font-weight: bold; display: flex; align-items: center; justify-content: center;
  box-shadow: 0 2px 4px rgba(0,0,0,0.2); z-index: 5;
}
.delete { background: #eb4d4b; }
.restore { background: #6ab04c; }

.student-name-main { font-size: 0.95rem; font-weight: 800; color: #2d3436; }
.label-fixed { font-size: 0.65rem; color: #f0932b; font-weight: bold; }
.label-random { font-size: 0.65rem; color: #b2bec3; }

/* --- 하단 컨트롤 --- */
.action-controls { padding: 0 16px 20px; }
.btn-primary {
  width: 100%; height: 56px; border-radius: 14px; border: none;
  background: #4834d4; color: #fff; font-size: 1.05rem; font-weight: bold;
  box-shadow: 0 8px 15px rgba(72, 52, 212, 0.3); margin-bottom: 12px;
}
.btn-primary:disabled { background: #cbd5e1; box-shadow: none; }
.btn-group-row { display: flex; gap: 10px; margin-bottom: 12px; }
.btn-secondary { flex: 1; height: 48px; border-radius: 12px; border: none; color: #fff; font-weight: bold; font-size: 0.85rem; }
.teacher { background: #686de0; }
.student { background: #00b894; }
.btn-text-danger { width: 100%; background: transparent; border: none; color: #b2bec3; font-size: 0.8rem; text-decoration: underline; padding: 10px; }

/* --- 모달 디자인 (태블릿 대응) --- */
.modal-backdrop {
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  background: rgba(0,0,0,0.6); backdrop-filter: blur(4px);
  z-index: 200; display: flex; align-items: center; justify-content: center; padding: 20px;
}
.modal-view {
  background: #fff; width: 100%; max-width: 480px; border-radius: 24px;
  overflow: hidden; display: flex; flex-direction: column; max-height: 85vh;
}
.modal-header { display: flex; justify-content: space-between; align-items: center; padding: 16px 20px; border-bottom: 1px solid #f1f2f6; }
.modal-tabs { display: flex; gap: 8px; }
.modal-tabs button { padding: 6px 12px; border-radius: 8px; border: 1px solid #dfe4ea; background: #f1f2f6; cursor: pointer; }
.modal-tabs button.active { background: #4834d4; color: #fff; border-color: #4834d4; }
.modal-close { background: transparent; border: none; font-size: 1.5rem; color: #b2bec3; cursor: pointer; }

.modal-body { padding: 20px; overflow-y: auto; flex: 1; }
.grid-input-form { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
.input-cell { display: flex; align-items: center; background: #f9f9f9; padding: 8px; border-radius: 10px; border: 1px solid #f1f1f1; }
.cell-no { font-size: 0.7rem; color: #b2bec3; margin-right: 8px; }
.cell-input { border: none; background: transparent; width: 100%; outline: none; font-size: 0.9rem; }

.bulk-textarea { width: 100%; height: 180px; border: 1px solid #dfe4ea; border-radius: 12px; padding: 12px; resize: none; margin-bottom: 10px; }
.btn-bulk-import { width: 100%; padding: 12px; background: #6ab04c; color: #fff; border: none; border-radius: 10px; font-weight: bold; }

.modal-footer { padding: 16px 20px; display: flex; gap: 10px; border-top: 1px solid #f1f2f6; }
.btn-modal-sub { flex: 1; padding: 12px; background: #fff5f5; color: #ff7675; border: 1px solid #ff7675; border-radius: 12px; cursor: pointer; }
.btn-modal-main { flex: 2; padding: 12px; background: #4834d4; color: #fff; border: none; border-radius: 12px; font-weight: bold; cursor: pointer; }

/* --- 캡처 스타일 전용 --- */
.capture-layout { padding: 40px; width: 600px; text-align: center; background: white; }
.cap-title { font-size: 1.8rem; margin-bottom: 20px; color: #333; }
.cap-desk { background: #333; color: white; padding: 10px; width: 200px; margin: 0 auto 30px; border-radius: 5px; font-weight: bold; }
.cap-grid-layout { display: grid; grid-template-columns: repeat(5, 1fr); gap: 15px; }
.cap-cell { border: 2px solid #333; height: 100px; position: relative; border-radius: 8px; display: flex; align-items: center; justify-content: center; }
.cap-no { position: absolute; top: 4px; left: 6px; font-size: 0.7rem; color: #999; }
.cap-name { font-size: 1.3rem; font-weight: bold; }
.cap-disabled { background: #eee; color: #999; border-color: #ccc; }

/* --- 커스텀 스크롤 --- */
.custom-scroll::-webkit-scrollbar { width: 5px; }
.custom-scroll::-webkit-scrollbar-thumb { background: #dfe4ea; border-radius: 10px; }

/* --- 태블릿 최적화 (가로/넓은 화면) --- */
@media (min-width: 600px) {
  .mobile-grid { gap: 16px; }
  .name-chip-grid { grid-template-columns: repeat(auto-fill, minmax(90px, 1fr)); }
  .seat-num { font-size: 0.75rem; }
  .student-name-main { font-size: 1.1rem; }
  .btn-primary { height: 64px; font-size: 1.2rem; }
}
</style>