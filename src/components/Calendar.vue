<template>
  <div class="wrap">
    <div class="left">
      <DayPilotNavigator
          selectMode="Week"
          :showMonths="3"
          :skipMonths="3"
          :selectionDay="selectionDay"
          @timeRangeSelected="onNavTimeRangeSelected"
      />
    </div>
    <div class="content">
      <DayPilotCalendar
          ref="calendarRef"
          viewType="Week"
          :startDate="startDate"
          :events="events"
          :durationBarVisible="false"
          timeRangeSelectedHandling="Enabled"
          eventDeleteHandling="Disabled"
          :contextMenu="contextMenu"
          @timeRangeSelected="onCalTimeRangeSelected"
          @beforeEventRender="onBeforeEventRender"
          @eventMoved="onEventMoved"
          @eventResized="onEventResized"
      />
    </div>
  </div>
</template>

<script setup>
import { DayPilot, DayPilotCalendar, DayPilotNavigator } from '@daypilot/daypilot-lite-vue'
import { ref, onMounted } from 'vue'

const calendarRef = ref(null)

const selectionDay = ref('2026-08-23')

const startDate = ref('2026-08-23')
const events = ref([])

const onNavTimeRangeSelected = (args) => {
  startDate.value = args.day
}

const onCalTimeRangeSelected = async (args) => {
  const modal = await DayPilot.Modal.prompt('Create a new event:', 'Event 1')
  const dp = args.control
  dp.clearSelection()
  if (modal.canceled) return
  dp.events.add({
    start: args.start,
    end: args.end,
    id: DayPilot.guid(),
    text: modal.result,
  })
}

const onBeforeEventRender = (args) => {
  if (!args.data.backColor) {
    args.data.backColor = '#2e78d6' // default color
    args.data.borderColor = '#0a5cd2'
  }
  args.data.fontColor = '#ffffff'
  args.data.backColor += 'cc' // make events semi-transparent
  args.data.areas = [
    {
      right: 5,
      top: 7,
      width: 25,
      height: 25,
      backColor: '#ffffff',
      fontColor: '#666666',
      padding: 4,
      symbol: '/icons/daypilot.svg#threedots-v',
      style: 'border-radius: 50%;',
      action: 'ContextMenu',
    },
  ]
}

const onEventMoved = () => {
  console.log('Event moved')
}

const onEventResized = () => {
  console.log('Event resized')
}

const contextMenu = new DayPilot.Menu({
  items: [
    {
      text: 'Delete',
      onClick: (args) => {
        const dp = calendarRef.value.control
        dp.events.remove(args.source)
      },
    },
  ],
})

function loadEvents() {
  events.value = [
    {
      id: 1,
      start: '2026-08-24T10:00:00',
      end: '2026-08-24T11:00:00',
      text: 'Event 1',
      backColor: '#6aa84f',
      borderColor: '#569838',
    },
    {
      id: 2,
      start: '2026-08-24T13:00:00',
      end: '2026-08-24T16:00:00',
      text: 'Event 2',
      backColor: '#f1c232',
      borderColor: '#d5a715',
    },
    {
      id: 3,
      start: '2026-08-25T13:30:00',
      end: '2026-08-25T16:30:00',
      text: 'Event 3',
      backColor: '#da5c41',
      borderColor: '#cc4125',
    },
    {
      id: 4,
      start: '2026-08-25T10:30:00',
      end: '2026-08-25T12:30:00',
      text: 'Event 4',
    },
  ]
}

onMounted(() => {
  loadEvents()
})
</script>

<style>
.wrap { display: flex; }
.left { margin-right: 10px; }
.content { flex-grow: 1; }
</style>
