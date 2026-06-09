# Working with batches

BullMQ has a few different patterns that are sometimes described as
"batches". They solve different problems, so it is useful to choose the one
that matches the workflow you need.

## Adding many jobs

Use [`Queue.addBulk`](../queues/adding-bulks.md) when you want to add several
jobs to the same queue in one call:

```typescript
import { Queue } from 'bullmq';

const queue = new Queue('paint');

await queue.addBulk([
  { name: 'paint', data: { color: 'red' } },
  { name: 'paint', data: { color: 'blue' } },
  { name: 'paint', data: { color: 'green' } },
]);
```

This is an insertion pattern. Each entry is still processed as its own job by
normal workers.

## Adding many flows

Use [`FlowProducer.addBulk`](../flows/adding-bulks.md) when the batch contains
several flow trees:

```typescript
import { FlowProducer } from 'bullmq';

const flowProducer = new FlowProducer();

await flowProducer.addBulk([
  {
    name: 'resize-image',
    queueName: 'image-pipeline',
    data: { imageId: '1' },
    children: [
      {
        name: 'write-thumbnail',
        queueName: 'image-pipeline',
        data: { imageId: '1', size: 'small' },
      },
    ],
  },
  {
    name: 'resize-image',
    queueName: 'image-pipeline',
    data: { imageId: '2' },
  },
]);
```

This is also an insertion pattern. Each flow keeps its own dependency tree.

## Processing a logical batch as one job

If your application needs to process several records together and acknowledge
the whole group with normal BullMQ workers, model the batch as one job whose
data contains an array:

```typescript
import { Queue, Worker } from 'bullmq';

const queue = new Queue('emails');

await queue.add('send-batch', {
  messages: [
    { to: 'first@example.com', subject: 'Welcome' },
    { to: 'second@example.com', subject: 'Welcome' },
  ],
});

const worker = new Worker('emails', async job => {
  for (const message of job.data.messages) {
    await sendEmail(message);
  }
});
```

This gives you one retry, completion, failure, and progress lifecycle for the
whole batch. Use it when that is the behavior you want.

If every item needs independent retries or independent completion events, add
the items as separate jobs instead.

## Worker-side batches

BullMQ Pro includes worker-side batch processing, where a worker can fetch and
process several jobs in one callback. See [BullMQ Pro batches](../../bullmq-pro/batches.md)
for the `batch` option, `minSize`, `timeout`, group affinity, and event
semantics.

The open-source `Queue.addBulk` and `FlowProducer.addBulk` APIs do not change
how workers fetch jobs. They only add jobs or flows efficiently.

## Tracking progress in real time

For a logical batch job, report progress from the worker and subscribe to it
with `QueueEvents`:

```typescript
import { QueueEvents, Worker } from 'bullmq';

const worker = new Worker('emails', async job => {
  const messages = job.data.messages;

  for (let index = 0; index < messages.length; index++) {
    await sendEmail(messages[index]);
    await job.updateProgress({
      processed: index + 1,
      total: messages.length,
    });
  }
});

const queueEvents = new QueueEvents('emails');

queueEvents.on('progress', ({ jobId, data }) => {
  console.log(`Job ${jobId} progress`, data);
});
```

For separate jobs added with `addBulk`, listen to the normal `completed`,
`failed`, and `progress` events for each job id.

## Read more

- [Adding jobs in bulk](../queues/adding-bulks.md)
- [Adding flows in bulk](../flows/adding-bulks.md)
- [Events](../events/README.md)
- [BullMQ Pro batches](../../bullmq-pro/batches.md)
