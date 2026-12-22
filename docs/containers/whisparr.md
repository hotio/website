---
hide:
  - toc
title: hotio/whisparr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/whisparr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/whisparr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project v2](https://github.com/whisparr/whisparr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-link-16: Upstream Project v3](https://github.com/whisparr/whisparr-eros){ class="header-links" target="_blank" rel="noopener" }  

<div id="tags-table">
  <table>
    <thead>
      <tr>
        <th>Tags <span class="twemoji" title="Click Tag to Copy"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M11 9h2V7h-2m1 13c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8m0-18A10 10 0 0 0 2 12a10 10 0 0 0 10 10 10 10 0 0 0 10-10A10 10 0 0 0 12 2m-1 15h2v-6h-2z"></path></svg></span></th>
        <th>Description</th>
        <th>Commit</th>
        <th>Last Updated</th>
      </tr>
    </thead>
    <tbody id="tags-table-body">
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag31213" onclick="CopyToClipboard('tag31213');return false;" class="tag-decoration">v2</div><div id="tag12436" onclick="CopyToClipboard('tag12436');return false;" class="tag-decoration">v2-271bd57</div><div id="tag11847" onclick="CopyToClipboard('tag11847');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag26747" onclick="CopyToClipboard('tag26747');return false;" class="tag-decoration">v2-v2</div><div id="tag20891" onclick="CopyToClipboard('tag20891');return false;" class="tag-decoration">v2-v2.3</div><div id="tag25300" onclick="CopyToClipboard('tag25300');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/271bd5700543b6c01df18acbb544e482bdac88a2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50974224776" target="_blank">2026-12-22 04:41:29</a></td></tr>
<tr><td><div id="tag11125" onclick="CopyToClipboard('tag11125');return false;" class="tag-decoration">v2-develop</div><div id="tag16473" onclick="CopyToClipboard('tag16473');return false;" class="tag-decoration">v2-develop-5839662</div><div id="tag12773" onclick="CopyToClipboard('tag12773');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag10344" onclick="CopyToClipboard('tag10344');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag12316" onclick="CopyToClipboard('tag12316');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag14988" onclick="CopyToClipboard('tag14988');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/58396623f9ad0704c374552a65903740b71caeb0" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50974232511" target="_blank">2026-12-22 04:41:33</a></td></tr>
<tr><td><div id="tag11518" onclick="CopyToClipboard('tag11518');return false;" class="tag-decoration">v3</div><div id="tag30566" onclick="CopyToClipboard('tag30566');return false;" class="tag-decoration">v3-d516d49</div><div id="tag7890" onclick="CopyToClipboard('tag7890');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag29395" onclick="CopyToClipboard('tag29395');return false;" class="tag-decoration">v3-v3</div><div id="tag13478" onclick="CopyToClipboard('tag13478');return false;" class="tag-decoration">v3-v3.6</div><div id="tag26446" onclick="CopyToClipboard('tag26446');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/d516d49cc2f36e29688f2c5059112987c563f9f4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50974267093" target="_blank">2026-12-22 04:41:47</a></td></tr>
<tr><td><div id="tag22901" onclick="CopyToClipboard('tag22901');return false;" class="tag-decoration">v3-develop</div><div id="tag15766" onclick="CopyToClipboard('tag15766');return false;" class="tag-decoration">v3-develop-5695205</div><div id="tag31571" onclick="CopyToClipboard('tag31571');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag32281" onclick="CopyToClipboard('tag32281');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag12825" onclick="CopyToClipboard('tag12825');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag15957" onclick="CopyToClipboard('tag15957');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/5695205b19f3728527ca3bca1571e43929360188" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50974238959" target="_blank">2026-12-22 04:41:35</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="whisparr" \
        -p 6969:6969 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="6969/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/whisparr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      whisparr:
        container_name: whisparr
        image: ghcr.io/hotio/whisparr
        ports:
          - "6969:6969"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=6969/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
